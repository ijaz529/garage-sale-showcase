# Garage Sale

A map-based peer-to-peer marketplace for anything nearby. Sellers list items or small services from their phone; buyers browse the map, chat, and pay in escrow before meeting at a public pickup spot. Pickup-only, **multi-currency**, 10% platform fee on paid listings, free listings as a first-class state.

Spiritual successor to **Just Print It** — same calm-editorial design language, same Expo + Supabase + Stripe stack, broader scope.

## Status

MVP feature-complete. Deploying to TestFlight + Play Console internal track.

## Stack

- **Mobile** — Expo + React Native + TypeScript (iOS + Android)
- **Backend** — Supabase (Postgres + RLS + Edge Functions on Deno)
- **Payments** — Stripe Connect (escrow + dual-confirm release, multi-currency)
- **Push** — Expo push notifications
- **Methodology** — Spec-driven development with [spec-kit](https://github.com/github/spec-kit)

## Features

- Map-based browsing with nearby-seller search
- Listings: paid + free as first-class states
- Multi-currency support
- Stripe escrow with dual-confirm release
- Chat with presence + push notifications
- Ratings (post-handover, both sides)
- Disputes with threaded messaging
- GDPR account deletion
- KYC via Stripe Identity

## Test coverage

- 32 pgTAP assertions (RLS deny-by-default, geo queries, order invariants, chat, search)
- ~85 Deno assertions (pricing math, webhook gates, push copy + suppression, deep-link routing)

## Code

Source code is private. Available on request — reach out via my profile.

---

*Built solo from Berlin.*
