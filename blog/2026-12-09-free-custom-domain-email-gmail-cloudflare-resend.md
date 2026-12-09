---
title: "Free Custom-Domain Email: Receive in Gmail, Reply from Your Own Address"
slug: free-custom-domain-email-gmail-cloudflare-resend
date: 2026-12-09
author: samundrak
author_title: JavaScript Dev
author_url: https://github.com/samundrak
author_image_url: 
 https://avatars1.githubusercontent.com/u/3079452?s=460&u=e5bd48488cb71b665ea5403192c6b8a963644a08&v=4
tags: [email, cloudflare, resend, gmail, dns, spf, dkim]
---

If you run a small site, you probably want `support@yourdomain.com` without paying for Google Workspace or another mailbox host. You can have it for free: mail to your domain lands in a normal Gmail inbox, and your replies go out from your domain instead of `@gmail.com`. This is the setup I used, plus the three problems I hit on the way.

<!-- truncate -->

## What you need

- A domain whose DNS is on Cloudflare
- A Gmail account
- A Resend account, if you want replies to come from your own domain

## The idea

Three small pieces do the work:

1. **Cloudflare Email Routing** forwards `support@yourdomain.com` to your Gmail. It is free.
2. **Gmail's "Send mail as"** lets you reply as `support@yourdomain.com`.
3. **Resend's SMTP** carries those replies, so they are signed with your own domain.

## Step 1: Forward incoming mail

In Cloudflare, open your domain, then Email, then Email Routing.

1. Add your Gmail address as a destination. Cloudflare emails it a verification link; click it.
2. Let Cloudflare add its DNS records: three MX records and a DKIM record.
3. Create a routing rule: `support` at `yourdomain.com` goes to your Gmail address.

Send a test message from another account. If it arrives in Gmail, receiving works.

## Step 2: Reply from your own address

In Gmail, go to Settings, then Accounts and Import, then "Send mail as", then "Add another email address".

- Enter `support@yourdomain.com` and keep "Treat as an alias" ticked.
- Use Resend's SMTP settings:

```text
SMTP server: smtp.resend.com
Port:        465 (secured connection using SSL)
Username:    resend
Password:    your Resend API key
```

- Gmail sends a confirmation email to `support@`. Forwarding delivers it to the same inbox, so click the link.

Then set "When replying to a message" to "Reply from the same address the message was sent to". Replies to support mail now go out as `support@` automatically.

Create the API key with sending access only, restricted to your domain. If a key ever ends up somewhere it should not be, delete it and make a new one.

## The three problems I hit

**1. Cloudflare would not add its records.** My domain already had an MX record from Resend's inbound email feature. A domain can only route incoming mail one way, so Cloudflare refused until I deleted that record. If you only use Resend to send, you will not have this record. If you use Resend's inbound inbox, switching to forwarding means new mail no longer arrives there.

**2. I almost ended up with two SPF records.** SPF tells receiving servers who may send mail for your domain, and a domain must have exactly one SPF record. Cloudflare wanted to add its own, and an old one from a mail provider I no longer used was already there. Two SPF records make the check fail, so I merged them into one:

```text
v=spf1 include:_spf.mx.cloudflare.net include:_spf.google.com ~all
```

Add any other senders to the same record. I also deleted the leftover verification and DKIM records from the old provider.

**3. Replies still came from `@gmail.com`.** Forwarding only handles incoming mail. Gmail does not reply as your domain until you add the "Send mail as" address in Step 2.

## Check it works

Reply to a test message from another account and open "Show original" on the reply. You want SPF, DKIM and DMARC all marked PASS, and the From address should be `support@yourdomain.com`. That is what I saw after setting this up.

## What this does not give you

This is forwarding plus a send-as address, not a hosted mailbox. Your domain has no inbox of its own, and a catch-all rule can attract spam, so I forward only the addresses I actually use. It is enough for a support address on a small project. If you need shared inboxes or several people on one address, use a paid mailbox service.
