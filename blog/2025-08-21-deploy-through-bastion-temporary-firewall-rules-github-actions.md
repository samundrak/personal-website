---
title: "Deploying From GitHub Actions Through a Bastion With Temporary Firewall Rules"
slug: deploy-through-bastion-temporary-firewall-rules-github-actions
date: 2025-08-21
author: samundrak
author_title: JavaScript Dev
author_url: https://github.com/samundrak
author_image_url: 
 https://avatars1.githubusercontent.com/u/3079452?s=460&u=e5bd48488cb71b665ea5403192c6b8a963644a08&v=4
tags: [github-actions, aws, ssh, bastion, security, deployment]
---

GitHub-hosted runners have no fixed IP address, so you cannot put one in an allow-list and leave it there. One way to deploy to private servers anyway is to open access for exactly one address, the current runner, for the length of the deploy, and close it again. This post walks through that pattern: the steps, the audit trail it leaves, and the failure case it does not handle by default. Hostnames, accounts and ports are placeholders.

<!-- truncate -->

This continues the CI/CD series after [reusable workflows in a shared repo](/blog/reusable-github-actions-workflows-shared-repo).

## The goal

The target servers are not reachable from the internet. A bastion host is, on one SSH port, and is restricted by a cloud security group. The deploy job needs a short-lived path from the runner to a target server, and it should leave nothing open afterwards.

## The sequence

```text
runner starts
   |
   v
1. find the runner's public IPv4          (a "what is my IP" endpoint)
2. assume the deploy role with OIDC       (no stored cloud keys)
3. security group: allow runner/32 -> bastion SSH port
4. ssh to the bastion, add a forward:
      bastion:<random high port>  ->  target:22
5. security group: allow runner/32 -> <random high port>
6. ssh/ansible to bastion:<random high port>   (lands on the target)
        ... deploy ...
7. security group: revoke the <random high port> rule
8. ssh to the bastion, remove the forward
9. security group: revoke the bastion SSH rule
```

Steps 1 to 5 build the path and 7 to 9 remove it in reverse order.

## The cloud login: OIDC, not keys

The runner proves who it is with a token GitHub issues for the job, and the cloud provider trusts that token for one specific role. There is no long-lived access key in the repository's secrets, and the role can be limited to the repos and branches that should deploy.

```yaml
permissions:
  id-token: write
  contents: read

steps:
  - uses: aws-actions/configure-aws-credentials@v4
    with:
      aws-region: ap-northeast-1
      role-to-assume: arn:aws:iam::<ACCOUNT>:role/<deploy-role>
```

The role only needs permission to add and remove ingress rules on one security group, plus whatever the deploy itself needs.

## Opening and closing the rules

Finding the address and opening the first rule:

```bash
ip=$(curl -s https://checkip.amazonaws.com)

aws ec2 authorize-security-group-ingress \
  --group-id "$SG_ID" \
  --ip-permissions "IpProtocol=tcp,FromPort=22,ToPort=22,IpRanges=[{CidrIp=${ip}/32,Description='Deployed by ${GITHUB_ACTOR} at ${NOW}'}]"
```

The description is cheap and valuable. Anyone looking at the security group during or after a deploy can see who opened the rule and when.

For the second hop the bastion forwards a random high port to the target. A random port per run avoids a fixed, guessable door:

```bash
PORT=$(shuf -i 20000-30000 -n 1)

ssh bastion "sudo firewall-cmd --add-forward-port=port=${PORT}:proto=tcp:toport=22:toaddr=${TARGET_IP}"
```

After that a second `authorize-security-group-ingress` opens `${PORT}` for the runner's address, and the deploy tool connects to `bastion:${PORT}` as if it were the target.

Cleanup runs the same commands backwards, with `revoke-security-group-ingress` and `--remove-forward-port`.

## Where this breaks

Reading a workflow like this closely turns up three things.

**Cleanup only runs when everything before it succeeded.** By default a step runs only if all earlier steps passed. If the deploy step fails, the revoke and remove steps are skipped and the rules stay open. Each cleanup step is marked `continue-on-error: true`, which protects the steps after it, but that does not make it run after an earlier failure. Add an explicit condition:

```yaml
- name: Revoke runner access
  if: always()
  run: |
    aws ec2 revoke-security-group-ingress \
      --group-id "$SG_ID" --protocol tcp --port "$PORT" --cidr "${IP}/32"
```

`if: always()` also runs when the job is cancelled, which is what you want for cleanup. This comes from reading the workflow, not from running a failing deploy and watching the rules stay behind, so treat it as a strong suspicion, not a measured result.

**A leftover rule is a /32 for an address that will belong to someone else.** The stale-rule risk is small, since the rule opens a single address on a port that still needs an SSH key. It still accumulates, and a security group has a limit on rules. A scheduled job that removes rules whose description timestamp is older than an hour makes a good backstop.

**`/32` is an IPv4 rule.** The address from the lookup is IPv4, and a runner that connects over IPv6 does not match it. The history of a pipeline like this often has an "IPv6" fix in it, a sign that someone hit exactly that. Check which address family the runner uses to reach your bastion, and force IPv4 if needed.

A related small risk: the random port comes from `shuf -i 20000-30000`, so two deploys running at the same time could pick the same port and step on each other's forward and rules. A lock, or a per-run port derived from the run id, removes the collision.

## Is it worth it?

It avoids a standing allow-list of CI addresses and avoids storing cloud keys, and the access window is as short as the deploy. The cost is a long sequence of steps that must clean up after themselves, including when something fails. Alternatives are a self-hosted runner inside the network, or a managed tunnel or session service. Those remove the firewall juggling entirely, at the price of running or paying for something. If you keep the bastion approach, put cleanup under `if: always()` first.

Next: [release notices and a release log as two small actions](/blog/release-log-and-slack-notifications-github-actions-custom-actions).
