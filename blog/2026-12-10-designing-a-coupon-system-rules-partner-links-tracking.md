---
title: "Designing a Coupon System: Rules, Partner Auto-Apply and Tracking"
slug: designing-a-coupon-system-rules-partner-links-tracking
date: 2026-12-10
author: samundrak
author_title: JavaScript Dev
author_url: https://github.com/samundrak
author_image_url: 
 https://avatars1.githubusercontent.com/u/3079452?s=460&u=e5bd48488cb71b665ea5403192c6b8a963644a08&v=4
tags: [coupons, nestjs, rules-engine, backend, design]
---

Take an online shop where discounts differ per product, per country and per partner, and where the people who set them are not developers. A coupon system for that has to be data-driven, strict about who may use what, and honest when it fails. This is a design that fits those needs: the data model, the rules, partner links that pick a coupon automatically, and how to track it. The shop, partner and coupon names below are made up.

<!-- truncate -->

## The data model

A coupon is a plain row. Restrictions are separate rows attached through a join table, and each redemption is recorded against the coupon and the user.

```text
+----------------+       +----------------------+       +----------------+
| coupons        |1    * | coupons_constraints  |*    1 | constraints    |
|----------------|-------|----------------------|-------|----------------|
| id             |       | coupon_id            |       | id             |
| code           |       | constraint_id        |       | name           |
| discount       |       +----------------------+       | rule (JSON)    |
| type (% / fix) |                                      +----------------+
| valid_from     |
| valid_till     |1    * +----------------------+
| total_usage    |-------| coupon_redemptions   |
| per_person     |       |----------------------|
| services[]     |       | coupon_id            |
+----------------+       | user_id              |
                         | state                |
                         +----------------------+
```

A constraint is a named row with a small JSON rule, for example `{ "value": [4821, 9930] }`. The name decides which rule reads it. That is the whole trick: restrictions can be attached, changed or removed from an admin panel without a deploy, and the code needs one rule class per kind of restriction.

## One small rule class per restriction

With NestJS and the `json-rules-engine` package, each restriction is a class with two methods. One computes a fact from the coupon, the product and the user. The other returns the rule that fact must satisfy, plus the error to raise when it does not. A plan restriction, trimmed down:

```ts
class PlanSpecificCoupon extends AbstractRule {
  getFactValue() {
    const constraint = this.coupon.constraints.find((c) =>
      c.name.includes('PlanSpecificCoupon'),
    );
    const allowed =
      !constraint || constraint.rule.value.map(String).includes(String(this.plan.id));
    return { PlanSpecificCoupon: allowed };
  }

  getRule() {
    return {
      conditions: { all: [{ fact: 'PlanSpecificCoupon', operator: 'equal', value: true }] },
      event: { type: 'PlanSpecificCoupon', params: { message: 'Coupon not allowed for this plan.' } },
    };
  }
}
```

The same shape covers the rest: active and expired, total usage, per-person usage, country, service, first-time buyers, loyal customers and self-only coupons. Validation runs every rule for each product in the cart and collects all failed events, so checkout can show a real reason instead of "invalid coupon".

```text
quote request (cart, user, coupon code)
        |
        v
load coupon + constraints
        |
        v
for each product in the cart:
   run rules: active -> expired -> usage -> per-person
              -> plan -> country -> service -> user type
        |
        +-- any rule fails --> return the failed events (messages)
        |
        v
apply discount to the total
```

Two details are worth copying. A coupon with no constraint of a kind is allowed, so a catch-all coupon needs no setup. And per-person usage counts only redemptions in a completed or processing state, so abandoned checkouts do not use up a customer's allowance.

## Allow-lists, and which id goes in them

Plan and country constraints are allow-lists: the coupon works only for the listed values. The trap is which id goes in the list. A product usually has an internal id and a second identifier from the supplier. The rule compares against the internal one. If someone pastes the supplier's id, the coupon is valid, attached and visible in the admin panel, and never matches.

## Partner links that choose the coupon

Partners send traffic with a link such as `?via=acme`. A separate code per link means a code to manage for every partner and every price change. So the link is not a coupon code. The frontend sends it to the API as `via`, and the API picks the coupon.

Each partner maps to a code prefix, say `ACME_`. On a quote with no explicit coupon, the API loads the currently valid percentage coupons whose code starts with that prefix, highest discount first. It validates each one against every product in the cart and takes the first that passes.

```text
quote request with via=acme, no coupon code
        |
        v
partner "acme" -> prefix "ACME_"
        |
        v
load valid % coupons starting with "ACME_", highest discount first
        |
        v
  for each candidate:
     validate against every product in the cart
        |-- passes --> use this coupon, stop
        |-- fails  --> try the next candidate
        |
        v
none passed --> no coupon
```

```ts
for (const candidate of candidates) {        // ordered by discount desc
  try {
    for (const item of cart) {
      await validate(candidate, userId, item.plan, { source: via });
    }
    return candidate.code;                   // best coupon valid for the whole cart
  } catch {
    // not applicable here, try the next one
  }
}
```

That gives a two-tier setup managed entirely from the admin panel: a catch-all `ACME_15` with no restriction, plus one coupon per hero product, such as `acme_spain60` restricted to that product, which wins there and nowhere else. A code typed by the customer always beats the automatic one.

## The silent failure that comes with auto-apply

Look at that `catch`. It makes auto-apply forgiving, and it is also why failures are invisible. If the best coupon is rejected for any reason, the customer quietly gets the next one, usually the 15% catch-all, and no error appears anywhere. Typing the same code by hand does show the real reason. Keep the fallback, but log which candidates were rejected and why.

## Tracking

Two things need tracking, and they are different.

**Redemptions** are recorded per user against the coupon, with a state. That record is what the per-person and total caps read, and it answers "who used which coupon".

**Partner attribution** is a different question. A visitor can arrive through a partner link, buy at full price, and leave no coupon trace. To count those sales, store the partner source on the order itself when it is created, next to the coupon.

```text
partner link (?via=acme)
        |
        +--> quote: pick coupon (or none)
        |
        +--> order created
                 |-- coupon redemption row (if a coupon applied)
                 |-- order.via = "acme"      (even with no coupon)
```

Reporting on top of this, such as sales per partner or revenue after discount, is not covered here.

## A debugging checklist for "the coupon doesn't apply"

Guessing is slow, and it is easy to guess wrong: a code prefix or a wrong id both sound plausible. Start with evidence. Send a quote request with the partner parameter, then another with the code typed in, and read the error the second one returns. Then check, in this order:

- **Service list.** A coupon is limited to the services it lists, and a one-letter typo in that value is enough to reject it. The typed-code quote returns "not applicable for this service", while the partner link silently falls back to the catch-all.
- **Plan constraint id.** Internal id, not the supplier's. Open the constraint and read the value.
- **Per-person usage of 1.** Fine for a one-shot promotion, but an auto-applied coupon is checked again when the order is created, and testers and repeat buyers will hit the limit.
- **Dates and type.** Valid-from in the past, valid-till in the future, and a percentage coupon if the partner logic only considers percentages.
- **Code prefix.** Auto-apply only sees coupons whose code starts with the partner's prefix. A well-named constraint on an oddly named coupon is never a candidate.
- **The product is not on the page.** A coupon can be valid for a product the listing page never shows. It works on the direct checkout link and looks broken everywhere else.

## What this design does not cover

Load and abuse behaviour are not covered: every rule runs per request against the database, and concurrent redemptions near a usage cap are a case to test before a big campaign. Fraud rules, stacking several coupons and refunds are also outside it.

The shape to keep is the data-driven one with small allow-list rules. Two things to add from day one: a log of rejected auto-apply candidates, and the partner source stored on the order.
