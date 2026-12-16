# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Two audiences, weighted equally:

- **Small service-business owners** (plumbers, electricians, dental offices and similar) who miss calls because they are on a job, on another line or closed. They come to the site to understand what the receptionist does and to ask for a quote.
- **Compliance reviewers** (SMS carrier registration and Google's app verification) who check that the site's consent flow, terms, privacy disclosures, pricing and refund policy are present, accurate and easy to find.

## Product Purpose

CEAC Holdings LLC sells an AI phone receptionist as a monthly subscription. When the owner can't pick up, it answers the business line, takes the caller's details, books appointments where the owner allows it, transfers urgent calls to the owner, and (if the owner opts in) texts the owner a summary after each call.

The site succeeds when an owner understands the service well enough to call or email for a quote, and when a reviewer can verify every required disclosure without asking.

## Positioning

Leaning toward two claims, not yet final:

- **Built for small service businesses**, not general call centers or large firms.
- **The owner stays in control**: the owner decides what the receptionist may book, urgent calls transfer to the owner, and a text summary follows every answered call.

Open decision: the sharper differentiator against other AI receptionists (Smith.ai, Ruby, Goodcall and others) is not decided. Do not invent one.

## Operating Context

- Owners evaluate the service on their phones, between jobs. The main actions are calling (202) 644-7965 or emailing support@ceacholdings.com.
- Quotes are given per business, based on the type of business and roughly how many calls it gets each week. There is no self-serve sign-up or checkout.
- SMS sign-up runs through an embedded Google Form, then the owner texts START to (202) 644-7965 to confirm.

## Capabilities and Constraints

- Static HTML and CSS served by GitHub Pages at ceacholdings.com. There is no build step and no JavaScript framework. A daily workflow checks the Pages domain verification.
- Pages: home, pricing, cancellation and refunds, privacy, SMS terms, SMS opt-in, 404.
- **Compliance wording is binding.** Preserve these exactly unless the user changes them:
  - The SMS consent statement.
  - The consent box is not ticked for the owner and is not required to submit the form.
  - Consent to texts is not a condition of purchase.
  - STOP/HELP instructions and the START confirmation step.
  - The Google Calendar Limited Use disclosure in the privacy policy.
  - The pricing terms: no charge before a written quote is accepted, no switching off service after one failed payment, no long-term contract.
- Legal pages carry effective dates. Changing their substance means changing the date.
- Terminology: "receptionist", "call notifications", "call summary", "owner", "quote".

## Brand Commitments

- Name: CEAC Holdings (legal entity: CEAC Holdings LLC).
- Voice, as it appears in the current copy: plain, factual, second person, short sentences, no hype. It states what the service does and doesn't do.
- Assets: favicon, apple-touch icon and Open Graph image in the repo root.

## Evidence on Hand

- One illustrative call summary on the home page, labeled as an example.
- No customers, testimonials, case studies, call recordings, usage numbers or press. **Do not invent any** of these, and don't present the example summary as a real call.

## Product Principles

1. Accuracy over persuasion: every claim on the site must be true today and defensible to a carrier or Google reviewer.
2. The owner is in charge: describe the receptionist as working for the owner, under the owner's rules.
3. Get to a quote fast: phone and email are always one tap away.
4. Disclosures are part of the product, not fine print: keep them findable and readable.
