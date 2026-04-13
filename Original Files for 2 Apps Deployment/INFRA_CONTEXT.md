# INFRASTRUCTURE & DEPLOYMENT — Complete Context

## 1. Business

**Owner:** Konstantinos — runs Lingshore translation agency in Athens (primary business). The bar/rooms is a seasonal second business.

**Property:** "12 Ακρόπολεις" — Café · Bar on a Greek island.
- Ground floor: café-cocktail bar (20 tables)
- First floor: 2–3 rentable rooms + Konstantinos's room
- Second floor: Father's residence

**Season:** ~May–October (~4.5 months)

**Staff:**
| Person | Shift | Role |
|---|---|---|
| Konstantinos | Evening/night | Cocktails, oversight |
| Father (65yo) | Morning + night | Billing, morning service |
| Cleaning lady | Mornings + night prep | Cleaning, prep |
| Server 1 | Morning | Service |
| Server 2 | Night | Service |

**Core problem:** Over-reliance on Konstantinos being physically present.

---

## 2. Architecture (decided, non-negotiable)

```
Frontend:  Cloudflare Pages (free tier, unlimited bandwidth)
Database:  Supabase free tier (cloud PostgreSQL 16)
Backups:   GitHub Actions hourly pg_dump → repo ($0)
Monitor:   UptimeRobot (keep-alive in winter, free)
Total:     $0/year
```

**Two apps, shared infra:**
- One GitHub account → two repos (or monorepo)
- One Cloudflare account → two Pages sites (e.g. bar.domain.com, rooms.domain.com)
- One Supabase project → one database, shared auth, separate tables

**Tech stack:**
- React + Babel CDN (single HTML files, NO build step)
- No backend server — Supabase handles auth + DB from browser
- Supabase JS client loaded via CDN: `<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2">`

---

## 3. Auth & Roles

Supabase Auth with email/password. Custom `profiles` table extends with role.

```sql
create table profiles (
  id uuid references auth.users primary key,
  name text not null,
  role text not null check (role in ('owner','family','server','bartender','cleaning')),
  active boolean default true,
  created_at timestamptz default now()
);
```

| Role | Bar App | Rooms App |
|---|---|---|
| Owner (Konstantinos) | Full access | Full access |
| Family (Father) | Orders + billing + analytics | Bookings + checkout |
| Server | Orders + payment | None |
| Bartender | Orders + bar queue | None |
| Cleaning | None | Room status + linen |

---

## 4. Database Schema

### Bar App Tables

```sql
create table bar_tables (
  id serial primary key,
  name text not null,
  capacity int default 4,
  zone text,
  active boolean default true
);

create table menu_categories (
  id serial primary key,
  key text unique not null,
  name_el text not null,
  name_en text not null,
  icon text,
  sort_order int default 0
);

create table menu_items (
  id text primary key,
  category_id int references menu_categories,
  name_en text not null,
  name_el text not null,
  price decimal(8,2) default 0,
  has_mocktail boolean default false,
  active boolean default true,
  sort_order int default 0
);

create table orders (
  id text primary key,
  table_id int references bar_tables,
  staff_name text,
  notes text,
  total decimal(8,2) default 0,
  status text default 'sent' check (status in ('sent','preparing','served')),
  created_at timestamptz default now(),
  created_by uuid references profiles
);

create table order_items (
  id serial primary key,
  order_id text references orders on delete cascade,
  item_id text references menu_items,
  item_name_en text not null,
  item_name_el text not null,
  qty int not null default 1,
  is_mocktail boolean default false,
  price_each decimal(8,2) default 0
);
```

### Rooms App Tables

```sql
create table rooms (
  id serial primary key,
  name text not null,
  type text not null,
  capacity int default 2,
  default_rate decimal(8,2) default 0,
  active boolean default true,
  sort_order int default 0
);

create table pricing_periods (
  id text primary key,
  name text not null,
  from_md text not null,
  to_md text not null,
  sort_order int default 0
);

create table room_period_rates (
  id serial primary key,
  room_id int references rooms on delete cascade,
  period_id text references pricing_periods on delete cascade,
  rate decimal(8,2) not null,
  unique(room_id, period_id)
);

create table bookings (
  id text primary key,
  room_id int references rooms,
  guest_name text not null,
  guest_email text,
  guest_phone text,
  guest_id_number text,
  guest_nationality text,
  source text not null default 'direct' check (source in ('booking_com','direct')),
  check_in date not null,
  check_out date not null,
  rate_per_night decimal(8,2),
  total decimal(8,2),
  deposit_amount decimal(8,2) default 0,
  deposit_method text check (deposit_method in ('bank','cash','card','paypal','booking_com')),
  receipt_type text default 'full' check (receipt_type in ('full','deposit','custom')),
  receipt_amount decimal(8,2),
  notes text,
  status text default 'confirmed' check (status in ('confirmed','checked_in','checked_out','cancelled','no_show')),
  created_at timestamptz default now(),
  created_by uuid references profiles,
  constraint check_out_after_check_in check (check_out > check_in)
);

create table competitors (
  id text primary key,
  name text not null,
  platform text not null,
  url text not null,
  active boolean default true
);

create table tax_settings (
  id int primary key default 1 check (id = 1),
  commission decimal(5,2) default 15,
  vat decimal(5,2) default 13,
  income_tax decimal(5,2) default 22,
  env_fee decimal(6,2) default 0.50,
  updated_at timestamptz default now()
);

create table inventory (
  id serial primary key,
  name text not null,
  qty int not null default 0,
  updated_at timestamptz default now()
);
```

### RLS Policies

```sql
alter table orders enable row level security;
alter table bookings enable row level security;
-- (enable on all tables)

create or replace function current_role_name()
returns text as $$
  select role from profiles where id = auth.uid();
$$ language sql security definer;

-- Bar: all authenticated read, owner/family/server/bartender write
create policy "bar read" on orders for select
  using (auth.role() = 'authenticated');
create policy "bar insert" on orders for insert
  with check (current_role_name() in ('owner','family','server','bartender'));

-- Rooms: owner + family manage
create policy "rooms read" on bookings for select
  using (current_role_name() in ('owner','family'));
create policy "rooms write" on bookings for all
  using (current_role_name() in ('owner','family'));

-- Linen: owner + family + cleaning read; owner + family write
create policy "inv read" on inventory for select
  using (current_role_name() in ('owner','family','cleaning'));
create policy "inv write" on inventory for update
  using (current_role_name() in ('owner','family'));
```

### Indexes

```sql
create index on bookings (room_id, check_in, check_out);
create index on bookings (status);
create index on orders (created_at);
create index on order_items (order_id);
```

### Seed Data

```sql
-- Pricing periods
insert into pricing_periods values
  ('p1','Έως 20 Ιουνίου','05-01','06-20',1),
  ('p2','21–30 Ιουνίου','06-21','06-30',2),
  ('p3','1–10 Ιουλίου','07-01','07-10',3),
  ('p4','11 Ιουλίου – 31 Αυγούστου','07-11','08-31',4),
  ('p5','1–12 Σεπτεμβρίου','09-01','09-12',5),
  ('p6','13 Σεπτεμβρίου – Τέλος','09-13','10-31',6);

-- Rooms
insert into rooms (name, type, capacity, default_rate) values
  ('Room 1','Double',2,60), ('Room 2','Twin',2,50);

-- Tax settings
insert into tax_settings (commission, vat, income_tax, env_fee)
  values (15, 13, 22, 0.50) on conflict (id) do nothing;

-- Linen inventory
insert into inventory (name, qty) values
  ('Sheets',8),('Undersheets',8),('Pillowcases',16),('Pillow protectors',8),
  ('Pillows',8),('Blankets',4),('Duvets',4),('Duvet covers',8),
  ('Bath towels',12),('Hand towels',12),('Beach towels',8),('Bath mats',4);

-- Menu categories
insert into menu_categories (key, name_el, name_en, icon, sort_order) values
  ('coffee','Καφές','Coffee','☕',1), ('refreshments','Ροφήματα','Drinks','🥤',2),
  ('tea','Τσάι','Tea','🍵',3), ('classics','Classics','Classics','🍹',4),
  ('signatures','Signatures','Signatures','✨',5), ('beer_spirits','Μπύρα & Ποτά','Beer & Spirits','🍺',6);
```

---

## 5. Deployment Plan (priority order)

**Do not proceed to step N+1 until N is confirmed working.**

1. **Repo + static deploy** — Commit both HTML files to GitHub. Deploy each to Cloudflare Pages. No Supabase yet.
2. **Supabase schema + seed** — Create project, run migration SQL above.
3. **Auth in rooms app** (simpler, fewer users) — Add Supabase JS CDN, login modal, session persistence.
4. **Data in rooms app** — Swap localStorage for Supabase reads/writes.
5. **Auth in bar app** — Same pattern.
6. **Data in bar app** — Swap in-memory for Supabase.
7. **RLS policies** — Apply per role matrix above.
8. **GitHub Actions backup** — Hourly pg_dump to repo.
9. **Offline service worker** — Cache shell, IndexedDB write queue, sync on reconnect, last-write-wins.

### Secrets (Konstantinos fills in after creating accounts)
- `SUPABASE_URL` — from Supabase project settings
- `SUPABASE_ANON_KEY` — from Supabase project settings
- Cloudflare account ID

---

## 6. Offline Strategy (critical — island WiFi is unreliable)

1. Service worker caches app shell
2. On read: try Supabase → fall back to cached data
3. On write: try Supabase → if offline, queue to IndexedDB → sync when back online
4. Conflict resolution: last-write-wins (acceptable for this scale)
5. Build this LAST, after everything works online

---

## 7. localStorage Migration Map (rooms app)

| localStorage key | Supabase table |
|---|---|
| `r_rooms` | `rooms` + `room_period_rates` |
| `r_bookings` | `bookings` |
| `r_inv` | `inventory` |
| `r_comp` | `competitors` |
| `r_periods` | `pricing_periods` |
| `r_tax` | `tax_settings` |
| `r_lang` | Keep in localStorage (no need to persist to DB) |

---

## 8. Constraints for Claude Code

- Do NOT change the visual design or UX of either app
- Do NOT add features not described in the context files
- Do NOT introduce a build step — apps must remain single HTML files
- Auth must work on mobile browsers
- Both apps share one Supabase project but deploy as two separate Cloudflare Pages sites

---

## 9. Design Principles

- **Infrastructure before feature polish** — set up accounts first
- **Schema portability** — plain SQL, no vendor lock-in
- **Custom automation > paid tiers** — evaluate critically
- **Iterative:** build → audit → fix → audit
- Minimal explanation, fast execution
- Evidence-based reasoning, push back on reflex recommendations
