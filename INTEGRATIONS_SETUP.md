# BERNIEMED External Integrations Setup & Testing Guide

All external integrations are structured cleanly with server-side secret isolation. The local platform runs fully out-of-the-box using the built-in SQLite database and deterministic clinical rules engine, and connects to external providers when environment variables in `.env` are configured.

## 1. Supabase (PostgreSQL, Auth, Storage, Edge Functions)
- **Migrations**: Apply `supabase/migrations/001_berniemed_schema.sql` and `supabase/migrations/002_rls_policies.sql` via `supabase db push`.
- **Edge Functions**: Deploy `supabase/functions/mpesa-daraja-webhook/index.ts`.
- **Required Env**: `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` (server-only).

## 2. M-Pesa Daraja Sandbox (Kenya) & International Gateways
- **Required Env**: `MPESA_ENV=sandbox`, `MPESA_CONSUMER_KEY`, `MPESA_CONSUMER_SECRET`, `MPESA_SHORTCODE`, `MPESA_PASSKEY`, `MPESA_CALLBACK_URL`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`.
- **Safety Rule**: Donations and invoices remain in `pending_webhook_confirmation` until a verified gateway webhook confirms settlement.

## 3. AI Health Assistant API
- **Required Env**: `OPENAI_API_KEY` (server-only), `AI_MODEL`.
- **Safety Rule**: The deterministic red-flag engine runs **before and independently of** any external AI API call so emergency guidance is never delayed. Unreviewed language translations restrict clinical advice.

## 4. Maps, Email, SMS & Push Notifications
- **Maps**: `VITE_MAPS_API_KEY` (Google Maps / Mapbox public key).
- **Email / SMS / Push**: `RESEND_API_KEY`, `AFRICASTALKING_API_KEY`, `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`.
- **Delivery Integrity**: Notification logs record `queued` or `provider_accepted` and never claim `delivered` until confirmed by provider delivery callback.
