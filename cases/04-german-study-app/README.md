# 04 · Paid web app for language learners

**German study app** · Digital product sold directly to students

| Role | Timeline | Status | Links |
|---|---|---|---|
| Product design, UX, development, deployment, onboarding and billing flow | 2026, released in stages alongside the course | Live: free demo and paid subscription | [Free demo](https://prueba.meridianine.com) |

## Context

Beginner German classes test students with typed fill-in-the-blank exams, where umlauts and exact conjugations are mandatory. Students had slides and textbooks but no structured way to practise the exact exam format between classes.

## Challenge

Build a study product that students would actually pay for: practice that feels like a game, mirrors the real exam, and can be sold and supported by one person without a back office.

## Approach

1. **Start from the customer.** Built for a real group of classmates first, so the content and the exam format are validated against the actual course.
2. **Free demo as the entry point.** Visitors try the first sessions at no cost; the demo stops after two sessions and ends in a single subscribe button.
3. **Game-style practice.** XP, short sessions and storytelling, with Spanish–German word memorisation. Exercises are original, never copies of course material.
4. **Exam mirror.** Vocabulary tests after each block of sessions (75% to pass, unlimited retries) and full integral tests of 90 questions in 3 sections of 30, like the real exam.
5. **Release in stages.** New content ships as updates tied to the course calendar, previewed first in a separate environment before production.

## Solution

```mermaid
flowchart LR
    A[Free demo] --> B[Subscribe button]
    B --> C[Subscription checkout]
    C --> D[WhatsApp Business onboarding]
    D --> E[Access granted in Cloudflare Access]
    E --> F[Paid app: city map, tests, monthly updates]
```

- **Learning map:** a path through German cities (Freiburg, Köln, Berlin, München, Hamburg), changing every 5 sessions, with a city test that unlocks the next one.
- **Gated access:** the demo and the paid app are separate; paying users are admitted through Cloudflare Access.
- **Customer support on one channel:** after paying, students land on a prefilled WhatsApp Business message with the details needed to activate their access.
- **Content pipeline:** class slides and textbook topics are turned into original practice exercises in a fixed design system, so every update looks and feels the same.

## Outcomes

- A functional, paid web product designed, built and deployed end to end by one person.
- Free-demo-to-subscription funnel and manual onboarding flow running in production.
- Multiple content releases shipped in stages without changing the design or breaking access.

## Next

Automate payment-to-access with n8n and webhooks, add more specialised modules, and offer the product to the language school.

**Stack:** Cloudflare (hosting, DNS, Access) · web app front end · Mercado Pago subscriptions · WhatsApp Business · GitHub

**Built with:** Claude as AI build partner, under my direction.

<sub>No customer data or payment details are shown. The demo is free and needs no registration.</sub>
