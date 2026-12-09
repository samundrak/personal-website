---
title: "Why Replies Sent Through Gmail's SMTP Can Miss Your Domain's DMARC (and How Resend SMTP Fixes It)"
slug: gmail-smtp-dmarc-alignment-resend-smtp
date: 2026-12-09
author: samundrak
author_title: JavaScript Dev
author_url: https://github.com/samundrak
author_image_url: 
 https://avatars1.githubusercontent.com/u/3079452?s=460&u=e5bd48488cb71b665ea5403192c6b8a963644a08&v=4
tags: [email, dmarc, spf, dkim, gmail, resend]
---

When you add `support@yourdomain.com` to Gmail's "Send mail as", the reply looks right: the From line shows your domain. But who actually signed that message is a separate question, and it decides whether your domain's DMARC check can pass. This post explains the difference and why sending through Resend's SMTP fixes it.

<!-- truncate -->

This is a follow-up to [Free Custom-Domain Email: Receive in Gmail, Reply from Your Own Address](/blog/free-custom-domain-email-gmail-cloudflare-resend), where I set up forwarding and replies.

## Three checks in one paragraph each

**SPF** asks whether the server that sent the message is allowed to send for the domain in the envelope sender (the hidden Return-Path address).

**DKIM** asks whether the message carries a valid cryptographic signature, and which domain signed it. The signing domain is the `d=` value in the DKIM header.

**DMARC** looks at the domain in the visible From line and asks for one thing: SPF or DKIM must pass, and the domain that passed must be aligned with the From domain. Aligned means the same domain, or in the default relaxed mode a subdomain of it. A message can pass SPF and DKIM for some other domain and still fail DMARC.

## What happens through Gmail's SMTP

With Gmail's own SMTP (`smtp.gmail.com`), the message leaves Gmail's servers. The From line says `support@yourdomain.com`, but as far as I understand it, Gmail signs the message as gmail.com and uses a Gmail envelope sender. SPF and DKIM can pass for gmail.com, and neither is aligned with `yourdomain.com`. So the DMARC result for your domain is a fail.

If your policy is `p=none`, which is what I use, nothing is rejected. But some receivers weigh a DMARC fail against the message, and a reply that lands in spam is a bad outcome for a support address.

One honest caveat: I explained this from how the protocols work. I did not send a reply through Gmail's own SMTP and read its headers, so I cannot tell you a real message went to spam.

## Why Resend SMTP fixes it

When you verify a domain in Resend, it gives you DNS records: a DKIM record at `resend._domainkey`, and a `send` subdomain for the envelope sender. Messages sent through Resend are signed with your domain's DKIM key, so the `d=` value is `yourdomain.com`. DKIM passes and is aligned, which is enough for DMARC to pass. The `send` subdomain also keeps SPF aligned in relaxed mode.

In Gmail, the only change is the SMTP server you give "Send mail as":

```text
SMTP server: smtp.resend.com
Port:        465 (secured connection using SSL)
Username:    resend
Password:    your Resend API key
```

Use a key with sending access only, restricted to your domain. After this change, my reply showed SPF, DKIM and DMARC all as PASS, with the From address as `support@`.

## A note on the SPF record

When I first set this up I added Google to my domain's SPF record:

```text
v=spf1 include:_spf.mx.cloudflare.net include:_spf.google.com ~all
```

I added `include:_spf.google.com` because I expected Gmail itself to send the replies. That include only matters for mail that Google sends with your domain as the envelope sender. With every reply going through Resend, it is probably not needed. I have left it in for now, and if you never send through Gmail you can leave it out. Remember that a domain must have exactly one SPF record, so merge senders into it rather than adding a second one.

## How to check your own setup

Reply to a message from another account, open the reply, and choose "Show original". Look for three results:

- SPF: PASS
- DKIM: PASS, with the signing domain shown as `yourdomain.com`
- DMARC: PASS

If DKIM says it was signed by gmail.com, the reply did not go through Resend, and you should re-check the SMTP settings in "Send mail as".

## What I did not test

I did not capture the headers of a Gmail-SMTP reply, so the spam angle stays a risk and not a measurement. I also left the DMARC policy at `p=none`. Moving to `quarantine` or `reject` is worth doing once you have confirmed that every sender you use passes.
