# Smokers Vine

Animated website for **Smokers Vine**, a Nairobi hookah service: event bookings, flavours and hookah rentals, with an admin dashboard behind it.

Live: https://hookah-website-two.vercel.app

## Features

- Immersive landing page with video, 3D and scroll-driven animation
- Flavour catalogue, rentals and event services, with a cart and booking flow
- Leads captured in the database and handed over to WhatsApp
- Admin dashboard for bookings, orders, deliveries, inventory, staff and analytics

## Tech stack

Next.js 16, React 19, TypeScript, Three.js / React Three Fiber, Spline, GSAP, Framer Motion, Zustand, Supabase, Resend

## Getting started

```bash
npm install
npm run dev
```

Create `.env.local` with:

| Variable | Purpose |
|----------|---------|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase public key |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-only Supabase key |
| `ADMIN_PASSWORD` | Admin sign-in password |
| `ADMIN_SECRET` | Long random value for the admin session |
| `RESEND_API_KEY` | Email sending |
| `NEXT_PUBLIC_APP_URL` | Public site URL |

Database setup is in `supabase/`: run `schema.sql` first, then `migration_staff.sql` and the seed files.
