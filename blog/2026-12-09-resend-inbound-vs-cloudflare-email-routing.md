---
title: "Resend Inbound or Cloudflare Email Routing? What Changes in Your MX Records"
slug: resend-inbound-vs-cloudflare-email-routing
date: 2026-12-09
author: samundrak
author_title: JavaScript Dev
author_url: https://github.com/samundrak
author_image_url: 
 https://avatars1.githubusercontent.com/u/3079452?s=460&u=e5bd48488cb71b665ea5403192c6b8a963644a08&v=4
tags: [email, cloudflare, resend, mx, dns, routing]
---

Both Resend and Cloudflare can receive email for your domain, but a domain's root can only send incoming mail to one place. I had Resend's receiving turned on and wanted my support mail in Gmail, so I switched to Cloudflare Email Routing. This is what the switch changes in DNS, and what you give up.

<!-- truncate -->

If you want the full setup, see [Free Custom-Domain Email: Receive in Gmail, Reply from Your Own Address](/blog/free-custom-domain-email-gmail-cloudflare-resend).

## What each one does

**Resend inbound** delivers mail for your domain to Resend. In my account that showed up as an Inboxes page with `support@yourdomain.com` and its messages. Resend also lets an app react to incoming mail, but I only used the dashboard inbox, so check Resend's docs for that route.

**Cloudflare Email Routing** does not store mail. It forwards `support@yourdomain.com` to a mailbox you already have, such as Gmail. It is free, and it needs your DNS to be on Cloudflare.

## What the MX records look like

Resend's receiving shows up as one MX record on the root of your domain. The Resend domain page lists it under "Enable receiving", and the value is a Resend host, in my case of the form `receive-<region>.forge.rmta.net`.

Cloudflare uses three MX records on the root, at different priorities:

```text
yourdomain.com  MX  route1.mx.cloudflare.net
yourdomain.com  MX  route2.mx.cloudflare.net
yourdomain.com  MX  route3.mx.cloudflare.net
```

It also adds a DKIM record and an SPF include (`include:_spf.mx.cloudflare.net`).

When I clicked "Add missing records", Cloudflare refused. Its message said existing non-Cloudflare MX records conflict with Email Routing and must be removed or updated first. The Resend MX was the conflict.

## How to switch

1. In Cloudflare DNS, delete the Resend receiving MX record on the root of the domain.
2. In Email Routing, click "Add missing records" so Cloudflare adds its three MX records and the DKIM record.
3. Merge SPF. A domain must have exactly one SPF record, so put the Cloudflare include into your existing record instead of adding a second one:

```text
v=spf1 include:_spf.mx.cloudflare.net ~all
```

4. Verify your Gmail address as a destination and create a rule, for example `support` goes to your Gmail.

## What you lose

- **Resend Inboxes and anything built on it.** New mail goes to Cloudflare, not Resend, so it no longer shows up in Resend's inbox or reaches an app that relied on it.
- **A stored copy at the provider.** Cloudflare forwards and does not keep mail. If the destination mailbox is full or unreachable, you are relying on the sending server to retry.

## What you do not lose

Sending through Resend keeps working. Its DKIM record, the `send` subdomain and the tracking records are separate from the root MX. After the switch, Resend still showed my domain as verified.

## Which one to pick

- **Pick Resend inbound** if an application needs to process incoming mail, for example to turn replies into tickets.
- **Pick Cloudflare Email Routing** if you want support mail in an inbox you read every day and do not need code to handle it.

You do not need to pick for good. If you change your mind, rolling back means deleting the three Cloudflare MX records and adding Resend's receiving MX again. Copy its exact value from the Records tab of your domain in Resend.

## What I did not test

I did not check that Resend's inbox stops receiving after the switch, and I did not try Resend's app-facing way of handling incoming mail. The first is what MX routing implies, and the second is outside what I set up.
