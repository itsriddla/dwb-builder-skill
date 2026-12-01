# M02 — Scheduling & booking locks
From: Shelly's Locs (deposits, btree_gist lock, CalDAV), BYND Studio (rooms/engineers, credits), ItsRiddla (calendar sync).

## Data
```sql
create extension if not exists btree_gist;
create table services (id uuid primary key default gen_random_uuid(), name text not null,
  duration_minutes int not null check (duration_minutes > 0), price_pence int not null,
  deposit_pence int not null default 0, active boolean not null default true, sort int default 0);
create table staff (id uuid primary key default gen_random_uuid(), name text not null, active boolean default true);
create table bookings (id uuid primary key default gen_random_uuid(),
  service_id uuid not null references services(id), staff_id uuid references staff(id),
  start_at timestamptz not null, end_at timestamptz not null check (end_at > start_at),
  customer_name text not null, customer_email text not null, customer_phone text,
  answers jsonb not null default '{}', status text not null default 'pending'
    check (status in ('pending','confirmed','cancelled','completed','no_show')),
  hold_expires_at timestamptz, stripe_session_id text unique, created_at timestamptz default now(),
  exclude using gist (coalesce(staff_id,'00000000-0000-0000-0000-000000000000'::uuid) with =,
    tstzrange(start_at, end_at, '[)') with &&) where (status in ('pending','confirmed')));
create table availability_overrides (id uuid primary key default gen_random_uuid(), date date not null,
  closed boolean default true, opens time, closes time, note text);
```
RLS: public can read active services; insert bookings only through a server function; owner (has_role admin) reads/updates all.

## Logic
- Weekly hours in a `workingHours` config (per day open/close) + overrides table for holidays.
- Slots = working hours − existing pending/confirmed bookings − calendar busy blocks, stepped by service duration + buffer, respecting min notice and max days ahead. Compute in Europe/London, store UTC (watch DST changes).
- Hold pattern: create booking `pending` with `hold_expires_at = now()+15min`, send to Stripe; webhook confirms; a scheduled cleanup cancels expired holds. The exclusion constraint makes double booking impossible even under races: catch error 23P01 and show "That slot was just taken".
- Reschedule RPC: allowed until the notice window; deposit carries over.
- Custom booking questions: config array → rendered form → saved in `answers` jsonb.

## Calendar sync
- Inbound: fetch Apple CalDAV (app-specific password stored as secret) or Google iCal URL; cache busy blocks in a table, refresh max every 15 min (cron route).
- Outbound: secret-token `.ics` feed route `/api/public/calendar/$token` listing confirmed bookings, private notes stripped.
