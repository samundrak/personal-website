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

I work on a travel eSIM shop where discounts differ per plan, per country and per partner, and the people who set them are not developers. A coupon system for that has to be data-driven, strict about who may use what, and honest when it fails. This is how the one I work on is put together, what I would keep, and the mistakes that cost me time. Company, partner and coupon names below are made up.

<!-- truncate -->

## A coupon is data, a constraint is a rule

The coupon itself is a plain row: a code, a discount, a type (percentage or fixed), valid-from and valid-till dates, a total usage cap, a per-person cap and a list of services it may be used on. Everything else is a constraint attached through a join table.

A constraint is a named row with a small JSON rule, for example `{ "value": [4821, 9930] }`. The name decides which rule reads it. That is the whole trick: ops can attach, change or remove restrictions from an admin panel without a deploy, and the code only needs one rule class per kind of restriction.

## One small rule class per restriction

The API is NestJS with the `json-rules-engine` package. Each restriction is a class with two methods: one computes a fact from the coupon, the plan and the user, and one returns the rule that fact must satisfy, plus an error to raise when it does not. Trimmed down, a plan restriction looks like this:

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

The same shape covers the rest: active and expired checks, total usage, per-person usage, country, service, first-time buyers, loyal customers and self-only coupons. Validation runs the rules for the cart's plan and collects every failed event, so the checkout can show a real message instead of "invalid coupon".

Two details are worth copying. A coupon with no constraint of a kind is allowed, so a catch-all coupon needs no setup. And per-person usage counts only orders in a completed or processing state, so abandoned checkouts do not burn a customer's allowance.

## Constraints are allow-lists, and ids are a trap

Plan and country constraints are allow-lists: the coupon works only for the listed values. The trap is which id goes in the list. A plan has an internal id and often a second identifier from the supplier. The rule compares against the internal one. If someone pastes the supplier's id, the coupon is valid, attached and visible in the admin panel, and never matches. Storing ids as strings in the JSON is fine here only because the rule compares both forms.

## Partner links that pick the coupon for you

Partners send traffic with a link such as `?via=acme`. We did not want a separate code per link, and we did not want a deploy every time a discount changed. So the link is not a coupon code. The frontend sends it to the API as `via`, and the API picks the coupon.

Each partner maps to a code prefix, say `ACME_`. On a quote with no explicit coupon, the API loads the currently valid percentage coupons whose code starts with that prefix, sorted by discount, highest first. It validates each one against every plan in the cart and takes the first that passes:

```ts
for (const candidate of candidates) {        // ordered by discount desc
  try {
    for (const order of cart) {
      await validate(candidate, userId, order.plan, { source: via });
    }
    return candidate.code;                   // best coupon valid for the whole cart
  } catch {
    // not applicable here, try the next one
  }
}
```

That gives a two-tier setup entirely from the admin panel: a catch-all `ACME_15` with no plan restriction, plus one coupon per hero plan, such as `acme_spain60` restricted to that plan, which wins on that plan and nowhere else. An explicitly typed code always beats the automatic one.

## The silent failure that comes with auto-apply

Look at that `catch`. It is what makes auto-apply forgiving, and it is also why failures are invisible. If the best coupon is rejected for any reason, the customer quietly gets the next one, usually the 15% catch-all, and no error is shown anywhere. Typing the same code by hand does show the real reason. I would keep the fallback but log which candidates were rejected and why.

## Tracking

There are two things to track and they are different. Redemptions are recorded per user against the coupon, with a state, which is what the per-person cap reads. Partner attribution is a separate question: a visitor can arrive through a partner link, buy at full price, and leave no coupon trace. To count those sales you store the partner source on the order itself.

I designed and tried the second approach as a column on the order, but it is not shipped in the code I am describing, so treat it as a recommendation. I also have not built reporting on top of either record.

## A debugging checklist for "the coupon doesn't apply"

I got the diagnosis wrong twice before checking the real endpoint. My first guess was the code prefix, the second was a wrong plan id. Both were reasonable and both were wrong for the coupon in question. What I would do first now: send a quote request with the partner parameter, then another with the code typed in, and read the error. In order, the things that actually bite:

- **Service list.** A coupon is limited to the services it lists, and one coupon had a one-letter typo in that value. The typed-code quote returned "not applicable for this service", and the partner link silently fell back to the catch-all. This was the confirmed cause.
- **Plan constraint id.** Internal id, not the supplier's. Open the constraint and read the value.
- **Per-person usage of 1.** Fine for a one-shot promotion, but an auto-applied coupon is also re-checked at order creation, and testers and repeat buyers will hit it. The coupons that worked had a high limit.
- **Dates and type.** Valid-from in the past, valid-till in the future, and percentage, not fixed, if the partner logic only considers percentages.
- **Code prefix.** Auto-apply only sees coupons whose code starts with the partner's prefix. A well-named constraint on an oddly named coupon will never be a candidate.
- **The plan is not on the page.** A coupon can be perfectly valid for a plan that the listing page never shows. It works on the direct checkout link and looks broken everywhere else.

## What I have not verified

I did not load-test the validation path, and I did not test abuse cases such as many concurrent redemptions of a coupon near its cap. Every rule above runs per request against the database, so I would want to know how that behaves under a traffic spike before a big campaign.

If I started again, I would keep the data-driven shape and the allow-list rules, and add two things on day one: a log of rejected auto-apply candidates, and the partner source stored on the order.
