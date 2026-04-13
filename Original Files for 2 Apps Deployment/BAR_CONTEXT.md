# BAR APP — Complete Context (`bar-app.html`)

## What This Is
A standalone PWA for managing orders, billing, inventory, and analytics at a seasonal café-cocktail bar on a remote Greek island. Single-file React+Babel CDN app (~227KB) with in-memory demo data. Production will use Supabase.

## Current State
- `DEMO=true` mode with mock data (orders reset on reload)
- 3476 lines, 7 views, ~48 features, 86 user actions mapped
- Bilingual Greek/English, light/dark theme (light default)
- 7 audit cycles, 0 bugs, 0 redundancies

## Design System
- **Aesthetic:** iOS-native / Apple HIG — matches the rooms app exactly
- **Font:** -apple-system, SF Pro Text, system-ui
- **Default theme:** Light (#f5f5f7 bg, #fff cards, #1a1a1a accent)
- **Dark theme:** Toggle in burger menu (#09090b bg, #18181b cards, #f5f5f7 accent)
- **Icons:** SVG stroke icons throughout (Lucide-style), no emoji in UI chrome
- **Cards:** White, border-radius 18px, no visible borders (hairline 0.5px)
- **Bottom nav:** Frosted glass (backdrop-filter blur), active icon gets black pill background
- **Touch targets:** ≥44px, safe area insets for iPhone notch
- **No voice recognition** — removed entirely

---

## Menu (6 categories, 114 items)

**Coffee (16):** Espresso single/double, Cappuccino single/double, Freddo Espresso/Cappuccino, Latte, Iced Latte, Flat White, Americano, Iced Americano, Greek Coffee single/double, Filtered V60, Nescafe Frappe, Matcha Latte

**Refreshments (22):** Fresh OJ, Aegean Lemonade, Refreshing Green, Ginger Story, Strawberry Drift, Pen Pineapple, Naked Banana, Mango Flicker, Dragons Breath, Passion Fix, Cococoo, Coca Cola/Zero, Orangeade Sprite, Soda/Tonic Water, Pink Grapefruit Soda, Ice Tea Lemon/Peach, Ginger Beer, Sparkling/Mineral Water

**Tea (16):** Green Wind, Jade Flower, Mastiha Chai, Mesogaia, Green Fragrant Garden, Goji Acai, Safran Chai, Detox Herbs Olympus, Ginseng Energy, Winter Health, Wellness Blend, Red Square, Matcha Chai, Mountain Tea, Green/Black Tea

**Classics (12, all €10):** Mai Tai✱, Negroni, Appletini, Espresso Martini, Old Fashioned, Paloma✱, Moscow Mule, Zombie✱, Margarita✱, Mojito✱, Gimlet✱, Garibaldi (✱ = mocktail available)

**Signatures (12, all €10):** Verdant, Solar Glow, GoGo Penguin✱, Aegean Snap, Smokey Nutcracker, Velvet Tide, Nautilus✱, Oaxaca, Berry Float, Rosso Mare, Nimbus, Parrots Gold✱

**Beer & Spirits (36):** Beers, spritzes, traditional Greek spirits, wines, spirits by tier

Non-cocktail prices at €0 pending actual price list. Mocktails tracked with dual counters.

---

## 7 Views

### 1. Orders (main)
- Collapsible table grid: 20 zone-labeled tables (Π1-4, Κ1-3, Α1-3, Τ1-4, Ε1-4, ΜΠ, Μ1) + TAKE. Occupancy counter. Guest count per table.
- 2×3 category grid with SVG icons → 2-col item cards
- Tap to add → expanded card: −/qty(tappable for direct input)/+, modifiers, per-item note, Done, mocktail toggle
- Search (fuzzy text match)
- Floating cart bar → review sheet
- Submit: debounced, soft ding, vibrate, auto-print bar ticket

### 2. Bar Display
Queue, urgency colors, Start/Done/Recall, takeaway badge, 5s refresh, notifications (audio+vibrate+toast+push)

### 3. Stock Report
Chat-style NLP (EL+EN): "add 3 vodka", "how much gin left"

### 4. Inventory
Stock levels (visual bars, low/expiring alerts), New Delivery, Delivery History (supplier filter), Invoices, Capacity (recipe-based, bottleneck)

### 5. Analytics
Today/Week/Month/Custom range. Revenue, ΦΠΑ, avg order, payments, hourly chart, top 15, categories, staff, void log, comps. Printable report (adapts title to period).

### 6. Settings
Menu prices + history + manual 86 toggle. Recipes + copy from. Users. Ops (shift/cash/closeout). Language toggle.

### 7. Login
PIN pad (64px) + password fallback

---

## Bill Features
Combined bill per table. 3 payment methods (cash+change calc, card+ref, comp). Tip (N/A/€0/€1/€2/€5/custom). Discount (5/10/15/20%/custom €). Void+recalc, reorder, transfer, merge, split by items, split by people (÷N), show to customer (fullscreen white), print (VAT), close table + auto-close >30m.

## 3 Notification Sounds
Submit: ding 880Hz 150ms. New order (barman): boop 520Hz 300ms. Ready (waiter): rising 660→880Hz.

## Navigation
Bottom: Orders | Bar | More (SVG icons, frosted glass, active=black pill). Burger: Stock Report, Inventory, Analytics, Settings + theme toggle.

## Mock Data
114 menu items, 12 modifiers, 13 recipes, 15 inventory items, 4 suppliers, 21 tables, price history, demo86Items set.

## localStorage Keys
None — fully in-memory. Supabase will add persistence.

## Not In This App
No rooms/bookings, no voice recognition, no room charge payment.

## Season 2 (need production data)
Period comparison, peak hour patterns, per-table avg spend, item profitability, staff speed metrics.
