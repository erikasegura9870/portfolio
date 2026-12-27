# 04 · Paid web app for language learners

**German study app** · Self-initiated digital product with a monthly subscription

| Role | Timeline | Status | Links |
|---|---|---|---|
| Product design, UX, development, deployment and onboarding flow | 2026, released in stages alongside the course | Live: free demo and monthly subscription; used by 5 classmates | [Free demo](https://prueba.meridianine.com) |

## Context

Beginner German classes test students with typed fill-in-the-blank exams, where umlauts and exact conjugations are mandatory. Students had slides and textbooks but no structured way to practise the exact exam format between classes.

## Challenge

Build a study tool I would use myself: practice that feels like a game, mirrors the real exam, and can be run and supported by one person without a back office.

## Approach

1. **Start from my own need.** Built to study for my own course, then shared with 5 classmates, so content and exam format are checked against the real course.
2. **Free demo as the entry point.** Visitors try the first sessions at no cost; the demo stops after two sessions and ends in a single subscribe button (recurring subscription through Mercado Pago).
3. **Game-style practice.** XP, short sessions and storytelling, with Spanish–German word memorisation. Exercises are original, never copies of course material.
4. **Exam mirror.** Vocabulary tests after each block of sessions (75% to pass, unlimited retries) and full integral tests of 90 questions in 3 sections of 30, like the real exam.
5. **Release in stages.** New content ships as updates tied to the course calendar, previewed first in a separate environment before production.

## Solution

```mermaid
flowchart LR
    A[Free demo] --> B[Subscribe button]
    B --> C[Recurring subscription: Mercado Pago]
    C --> D[WhatsApp Business onboarding]
    D --> E[Access added manually in Cloudflare Access]
    E --> F[Paid app: city map, tests, monthly updates]
```

- **Learning map:** a path through German cities (Freiburg, Köln, Berlin, München, Hamburg), changing every 5 sessions, with a city test that unlocks the next one.
- **Gated access:** the demo and the paid app are separate; paying users are admitted through Cloudflare Access.
- **Onboarding on one channel:** after subscribing, students land on a prefilled WhatsApp Business message with the details needed to activate their access.
- **Content pipeline:** class slides and textbook topics are turned into original practice exercises in a fixed design system, so every update looks and feels the same.

## Outcomes

- A functional web product designed, built and deployed end to end by one person.
- Used by 5 classmates, who pay a recurring monthly subscription through Mercado Pago.
- Free-demo-to-paid flow and onboarding in production. Access is provisioned manually, a deliberate choice at course scale: no payment API integration yet.
- Multiple content releases shipped in stages without changing the design or breaking access.

## Next

Automate payment-to-access with n8n and Mercado Pago webhooks, add more specialised modules, and offer the product to the language school.

**Stack:** Cloudflare (hosting, DNS, Access) · web app front end · Mercado Pago · WhatsApp Business · GitHub

**Built with:** Claude as AI build partner, under my direction.

<sub>No user data or payment details are shown. The demo is free and needs no registration.</sub>
