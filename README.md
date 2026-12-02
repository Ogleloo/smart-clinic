# Smart Clinic

Queue and appointment management for walk-in clinics. Patients book ahead, check in, and follow their live queue position and estimated wait. Reception, nurses and admins manage the queue from role-based portals.

**Live demo:** https://smart-clinic-alpha.vercel.app
**Demo logins:** [patient / nurse / receptionist / admin]

## Highlights
- Live queue position and wait estimates (Supabase Realtime)
- Four roles with Row Level Security on every table (44+ policies)
- Atomic "call next patient" workflow, skip/undo, emergency priority
- Scheduled auto no-show handling (pg_cron)
- Public waiting-room display for patients without smartphones
- Playwright end-to-end test suite

## Stack
Next.js, TypeScript, Tailwind CSS 4, Supabase (Postgres, Auth, Realtime, RLS), Playwright, Vercel
