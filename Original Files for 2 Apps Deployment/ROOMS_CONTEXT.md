# ROOMS APP — Complete Context (`rooms.html`)

## What This Is
A standalone PWA for managing room bookings, pricing, guest info, and linen inventory at the same Greek island café-bar. Single-file React+Babel CDN app (~1241 lines) with localStorage persistence. Audited through ~15 rounds.

## Current State
- localStorage-based (keys: `r_rooms`, `r_bookings`, `r_inv`, `r_comp`, `r_periods`, `r_tax`, `r_lang`)
- Bilingual Greek/English
- Default 2 rooms active (configurable 1–4)

---

## 6 Tabs

### Overview
- Room status cards with colored top bar: black=occupied, green=free, red=overdue
- Today's arrivals/departures stat strip
- Next 7 days panel (upcoming arrivals/departures)
- Season summary: occupancy %, booking count, revenue (shows — when no bookings)
- Double-booking conflict alerts
- Tap room card → booking detail

### Bookings
- Search by guest name or phone
- Filter by status (All, Confirmed, Checked in, Checked out, Cancelled, No show)
- CSV export (respects current filter)
- Booking cards: status chip, overdue badge, ⚠ Double badge for conflicts
- Conflict detection pre-computed as Set (O(n))

### Calendar
- Month navigation
- Room colors: Room 1=indigo, Room 2=teal, Room 3=crimson, Room 4=orange
- Filled pill = Booking.com, outlined = Direct
- Legend references SRC_L constants

### Pricing
- Room selector + check-in/out pickers (check-in advancing check-out automatically)
- Booking.com price (auto from period breakdown, manual override)
- Full breakdown: commission, VAT, income tax, environmental fee
- Walk-in comparison side by side
- Minimum walk-in price for same net profit
- Tax parameters link → navigates to Settings
- Competitors list with one-tap open + auto date injection into URLs

### Stock (Linen)
- Inventory with +/− counters
- Add/remove items
- Edit mode (reveal delete buttons)

### Settings
- Room config: name, type, capacity, rates per period + default
- Tax parameters: commission %, VAT %, income tax %, env fee €/night (persisted)
- Pricing periods manager (add/edit/delete with inline confirm, reset with inline confirm)
- Competitors manager (name, platform, URL, edit/delete)

---

## Data Model

**Sources:** `booking_com`, `direct`
**Statuses:** `confirmed`, `checked_in`, `checked_out`, `cancelled`, `no_show`
**Deposit methods:** `bank`, `cash`, `card`, `paypal`, `booking_com`
**Receipt types:** `full`, `deposit`, `custom`

**Booking fields:** room_id, guest_name, guest_email, guest_phone, guest_id_number, guest_nationality, source, check_in, check_out, rate_per_night, total, deposit_amount, deposit_method, receipt_type, receipt_amount, notes, status, id, _isNew (ephemeral)

**Room fields:** id, name, type, capacity, default_rate, period_rates: {periodId: rate}

**Default periods:**
| Period | Dates |
|---|---|
| Έως 20 Ιουνίου | 05-01 → 06-20 |
| 21–30 Ιουνίου | 06-21 → 06-30 |
| 1–10 Ιουλίου | 07-01 → 07-10 |
| 11 Ιουλίου–31 Αυγούστου | 07-11 → 08-31 |
| 1–12 Σεπτεμβρίου | 09-01 → 09-12 |
| 13 Σεπτεμβρίου–Τέλος | 09-13 → 10-31 |

**Default rooms:** Room 1 (Double, cap 2, €60), Room 2 (Twin, cap 2, €50)

**Default inventory:** Sheets (8), Undersheets (8), Pillowcases (16), Pillow protectors (8), Pillows (8), Blankets (4), Duvets (4), Duvet covers (8), Bath towels (12), Hand towels (12), Beach towels (8), Bath mats (4)

**Tax defaults:** Commission 15%, VAT 13%, Income tax 22%, Env fee €0.50/night

---

## Pricing Calculator Math
```
Booking.com:
  commAmt = gross × comm/100
  afterComm = gross − commAmt
  netBVat = afterComm / (1 + vat/100)
  vatAmt = afterComm − netBVat
  itaxAmt = netBVat × itax/100
  bNet = netBVat − itaxAmt − (env × nights)

Walk-in:
  wiNetVat = gross / (1 + vat/100)
  wiVat = gross − wiNetVat
  wiItax = wiNetVat × itax/100
  wiNet = wiNetVat − wiItax − (env × nights)

Min walk-in for same profit:
  minWI = (bNet + envTotal) / (1 − itax/100) × (1 + vat/100)
```

---

## Key Behaviors
- **Rate suggestion:** Triggers on check-in+check-out set. Single period → shows rate+name. Multi-period → blended average + "avg N periods". Tap to apply.
- **Remove room:** Blocks if room has active bookings → flash message. Clears historical bookings on removal.
- **Confirm flows:** No window.confirm anywhere — all inline (delete booking, delete/reset period).
- **Season calculation:** Dynamic from period definitions, not hardcoded.
- **Booking detail:** Modal with all fields, status action buttons, inline delete confirm panel.
- **Double-booking detection:** Pre-computed Set, badge on affected booking cards.

---

## Not In This App
- No bar orders, no menu, no inventory (bar-side)
- No staff scheduling
- No payment processing

## Legal
- Greek law requires guest registry (guest_id_number field)
- Guest PII → GDPR compliance needed in production
