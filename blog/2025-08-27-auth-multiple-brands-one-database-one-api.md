---
title: "One Database, Several Brands: Handling Auth for Multiple Services in the Same API"
slug: auth-multiple-brands-one-database-one-api
date: 2025-08-27
author: samundrak
author_title: JavaScript Dev
author_url: https://github.com/samundrak
author_image_url: 
 https://avatars1.githubusercontent.com/u/3079452?s=460&u=e5bd48488cb71b665ea5403192c6b8a963644a08&v=4
tags: [authentication, cognito, multi-tenant, nestjs, jwt, architecture]
---

Picture one product sold through several storefronts. They share a catalogue, an order system and a payment integration, so it makes sense to run one API and one database. But each storefront has its own brand, its own customers and its own expectations: someone who signed up on one site does not expect to appear on another. This post walks through a way to handle authentication for that setup, the flows and the data model behind it, and an honest list of what it costs. The brands are called `shop`, `partner` and `outlet` here, and everything is generic.

<!-- truncate -->

## The problem in one picture

There are two easy answers, and both have a catch. Share everything and a customer's account, orders and emails are visible across brands. Split everything and you maintain several copies of the same API and database.

The middle path keeps one deployment and gives every request a brand:

```text
 shop site      partner site     outlet site
     |               |                |
     |  each request carries a brand  |
     +---------------+----------------+
                     |
                     v
              +-------------+          +------------------+
              |   one API   |--------->| identity service |
              +------+------+  verify  | (hosted logins,  |
                     |         tokens  |  password reset) |
                     v                 +------------------+
              +-------------+
              | one database|
              | users carry |
              | a brand     |
              +-------------+
```

The identity service handles passwords, verification emails and tokens. The database holds the business data. The brand is what lets one table of users behave like three separate populations.

## The brand on every request

The frontends are separate apps, so the cleanest signal is a header they all send. A shared API client adds it once:

```ts
// shared frontend API client
if (brand) config.headers['x-brand'] = brand;
```

On the server, a small decorator reads the header and does two things that matter. It allow-lists the value, and it falls back to a default when the value is missing or unknown:

```ts
enum Brand { SHOP = 'SHOP', PARTNER = 'PARTNER', OUTLET = 'OUTLET' }

const BrandFromRequest = createParamDecorator((_, ctx) => {
  const req = ctx.switchToHttp().getRequest();
  const value = req.headers['x-brand'];
  return Object.values(Brand).includes(value) ? value : Brand.SHOP;
});
```

Controllers that register, log in or reset a password take the brand as a parameter, so every account operation knows which population it is acting on.

## Checking a token and finding the person

For protected endpoints the work happens in the authentication strategy. The identity service signs tokens, and the API verifies them against the service's published public keys, then maps the token to a row in its own database:

```text
request with  Authorization: Bearer <token>  and  x-brand: PARTNER
        |
        v
verify the token
   - signature (RS256, public keys fetched and cached)
   - issuer
   - expiry
        |
        v
brand = allow-listed header value (default if unknown)
        |
        v
cache lookup, key = "<subject>:<brand>"       (1 hour)
        |-- hit  --> user
        |-- miss --> database: user where id matches subject AND brand matches
                        |-- found --> cache it
                        |-- not found --> look in the linked-accounts table
                                 |-- found --> the user it points to
                                 |-- not found --> reject
        |
        v
request.user = { appId, userId, username, corporateId }
```

The result is a small object the rest of the code uses. Nothing downstream needs to know about tokens.

Two design points are worth noticing:

- **The cache key includes the brand.** If it held only the token subject, a user cached under one brand could be served to a request that asked for another. The key must contain everything the lookup depends on.
- **The cache is a time window, not a truth.** A cached user stays valid for the hour even if the account was changed or disabled in the meantime. For a storefront that is a reasonable trade for fewer database reads. For anything where instant revocation matters, shorten the time or delete the key on change.

## The data model

```text
+---------------------+        +----------------------------+
| users               |1     * | linked_accounts            |
|---------------------|--------|----------------------------|
| id                  |        | users_id                   |
| user_id  (unique)   |        | identity_sub   (unique)    |
| username (unique)   |        | identity_name  (unique)    |
| email    (NOT unique)|        | provider (password/social) |
| brand               |        | enabled                    |
| phone_number        |        +----------------------------+
| provider            |
| is_verified         |1     * +----------------------------+
| source              |--------| orders, coupons, carts ... |
+---------------------+        +----------------------------+
```

The detail that makes the whole design work is the email column: it is not unique. Uniqueness lives in `user_id` and `username`, which are random identifiers, and in the linked-accounts table. The same email address can therefore exist once per brand, each with its own password, orders and settings.

The linked-accounts table solves a different problem. One person might sign up with a password and later try the "continue with a social provider" button. They are one human with two ways in. Each way in is a row here, and both rows point to the same user. The subject and name stored in it carry the brand as a suffix (`<subject>:<brand>`), so the unique constraints still hold when the same identity appears in more than one brand.

## Signup, guests and social login

Registration is where the brand does its most visible work.

```text
signup with email E on brand B
        |
        v
is there a password user with email E in brand B?
   |-- yes, a normal one      --> error: email already registered
   |-- yes, a guest           --> upgrade it (below)
   |-- no
        |
        v
is there a social-login user with email E in brand B?
   |-- yes --> error: this email is registered through a social provider
   |-- no
        |
        v
create the identity with a random username,
store "<brand>:<source>" in a profile attribute,
create the matching user row with brand B
```

A few details worth copying:

- **Every check is scoped to the brand.** The lookup is by email and brand together, so the same email on another brand is not a conflict.
- **The identity username is a random id, not the email.** The email is only an attribute. That is what allows the same email to appear several times in one identity pool.
- **Guests are upgraded, not duplicated.** A customer can check out without an account, which creates a user marked as an unverified guest. If they later sign up with the same email on the same brand, the code finds that guest row and gives it a password instead of creating a second user, so their earlier orders stay attached.
- **Social and password logins collide on purpose.** Signing up by password when a social account exists for the email is refused with a clear message. Logging in with a social provider when a password account exists creates a linked-account row and returns the existing user. Without this you end up with two accounts for one person.
- **Phone numbers get the same scoping.** In production a phone number can only belong to one user per brand.

## Pros and cons

| Good | Cost |
| --- | --- |
| One codebase, one deployment, one set of migrations | Every account query must remember the brand filter |
| Shared catalogue, pricing, orders and payments, with no syncing between systems | A bug in the filter leaks one brand's customers to another |
| Separate customer populations per brand, with separate passwords and emails | The brand arrives as a client header, not as something the token proves |
| Cheap to add a brand: a new value, a new frontend, a new row of settings | Reporting across brands needs care, since "a user" is now per brand |
| One identity service to operate | Brand-level differences leak into shared code as `if (brand === ...)` |

The first and last rows in the cost column are the ones that grow over time. A filter that has to be written correctly in every query will eventually be missed in one.

## Alternatives, and when to pick them

| Approach | Pick it when |
| --- | --- |
| **Brand column (this post)** | Brands share most data and the team is small. Fast to build and cheap to run. |
| **Brand as a signed claim in the token** | You can issue tokens per brand. The brand is then proven, not asserted by a header. |
| **An identity pool per brand** | Brands need genuinely separate logins, branding on hosted pages or different password rules. More to operate. |
| **A database per brand** | Regulation or contracts require hard isolation. The strongest isolation and the highest cost. |

The header design is the weakest on one specific point: the token proves who the person is, but not which brand they are allowed to act as. In this design the lookup compensates. It requires a user row that matches both the token's subject and the brand, so presenting another brand's header simply finds nothing. That is a property of the lookup, though, and not of the token. If the lookup ever loosens, nothing else stops the mix-up.

## What goes wrong, and what to do differently

**Loose matching in lookups.** Matching an id with `contains` instead of equality works every time in testing and is the kind of line that causes trouble later. Identity lookups should use exact matches. If a legacy format forces something looser, write the reason next to it.

**Options that are silently ignored.** Authentication libraries take option objects, and a misspelled key is not an error. It is just not read. A token option whose name carries a stray prefix can leave a check, such as the audience, quietly switched off. After wiring any security option, test that the check actually rejects a bad token.

**A silent fallback to the default brand.** An unknown or missing header resolves to the default brand. That is convenient for old clients and risky for new ones: a typo in a new frontend logs everyone into the default population and nothing complains. Log every fallback for a while, and consider rejecting unknown values on write endpoints.

**Cache keys that omit a dimension.** Covered above, and worth repeating, since it is the easiest bug to ship and the hardest to see.

**Brand checks scattered through business code.** The less business code knows about brands, the better. Put brand-specific behaviour in configuration, such as templates, currencies or allowed payment methods, so the code reads settings and does not branch on names.

**No negative tests.** The tests that matter here are the ones that fail on purpose: a token for brand A presented with brand B, the same email on two brands, a guest upgrade, a social login against an existing password account. They are the first thing to write and the first to be skipped.

Starting again, a better design would put the brand in the token as a claim, or at least check it against the user's stored brand in one central place. It would add a guard so that a query without a brand filter fails in tests, and it would write the cross-brand tests before the second brand ships.

## What this post does not cover

None of this was security-tested for the article. There was no attempt to cross brands with forged headers, no load test of the cache, and no review of the identity service's own settings such as password policy. The descriptions of how login and signup behave come from reading the code. If you copy the design, add the negative tests above before you rely on it.
