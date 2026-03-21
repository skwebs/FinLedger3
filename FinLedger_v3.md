# 💰 FinLedger v3.1

Personal finance tracker — single HTML file, no build step, runs on GitHub Pages.

**Stack:** Vanilla JS · Supabase (DB + Auth) · SheetJS (Excel) · DM Sans / Syne / JetBrains Mono

---

## Quick Start

1. Create a free project at [supabase.com](https://supabase.com)
2. **Disable email confirmation** → Supabase Dashboard → Authentication → Settings → uncheck "Enable email confirmations" → Save *(required — otherwise signup shows "email not verified" error)*
3. Open FinLedger → enter Supabase URL + Anon Key
4. Run the SQL schema (shown inside the app) in Supabase → SQL Editor
5. Sign up with email + password → done

---

## Authentication

- Email + password login via Supabase Auth
- Session persists across reloads automatically (`persistSession + autoRefreshToken`)
- Every account and transaction is private per user (Row Level Security)
- Sign Out in Settings ⚙

### Using on a New Device / Browser
Settings ⚙ → **Copy Login Link** → open the link on the new device.  
The link encodes your Supabase URL + key into the URL hash. Open it once and you're connected instantly. The anon key is public by design — RLS policies protect your data.

### Common Auth Errors

| Error | Fix |
|---|---|
| "Email not confirmed" | Supabase → Authentication → Settings → disable "Enable email confirmations" |
| Login on reload | Same fix above — no session is created until email confirmation is disabled |
| "Connect Supabase" on new device | Use the Login Link from Settings ⚙ |

---

## Account Types

| Type | Icon | Balance Logic |
|---|---|---|
| Bank Account | 🏦 | Real cumulative balance |
| Credit Card | 💳 | Balance + billing cycle tracking |
| Savings | 🏆 | Real cumulative balance |
| Cash / Wallet | 💵 | Real cumulative balance |
| Investment | 📈 | Real cumulative balance |
| Person | 🤝 | Positive = they owe you · Negative = you owe them |

### Person Account
Tracks money lent and borrowed from individuals.

- **Lent / Paid for them** (income) → increases what they owe you
- **Received / They repaid** (expense) → reduces what they owe you
- Transaction form labels update automatically for person accounts
- Use Transfer to move cash between your bank and a person simultaneously

---

## Accounts Page — Grouped View

Accounts are organized into groups. Each group heading shows a relevant summary:

- **Credit Cards** → total billing cycle spend (not calendar month)
- **Bank / Savings / Cash / Investment** → sum of real balances
- **People** → net position (owed to you vs you owe)

---

## Hybrid Balance System

**Credit Cards** — tracked per billing cycle, not per month.  
Billing day configurable (day 5 = cycle 6th prev → 5th this month).  
Cycle navigation: ‹ Prev / Next › in account detail page.

**All Other Accounts** — tracked by calendar month via header picker.  
Real running balance maintained at all times.

---

## Import / Export (All Transactions tab)

### Export
- **Export CSV** — all transactions as `.csv`, UTF-8 with BOM (opens correctly in Excel)
- **Export XLSX** — native Excel format with column widths pre-set

Exported columns: Date · Time · Description · Amount · Type · Category · Account · To Account

### Import
Supports `.csv`, `.xlsx`, `.xls` files (bank statements, other apps, etc.)

1. Upload file (tap or drag & drop)
2. Auto-detects columns by name (supports Indian bank statement formats)
3. Also supports separate **Debit / Credit** column formats
4. Column mapping UI — verify or override auto-detection
5. Review every row before saving — edit description, type, category per row
6. Select/deselect individual rows
7. Save selected rows to Supabase

**Supported column names (auto-detected):**  
Date, Time, Description/Narration/Particulars, Amount/Debit/Credit, Type, Category, Account

---

## Transactions

- Types: Expense · Income · Transfer
- Every transaction stores **date + time** (`txn_at` timestamptz)
- Tap row → expand → Edit or Delete inline
- Balance auto-updates on add, edit, delete

### Categories
Food · Grocery · Transport · Fuel · Shopping · Health · Entertainment · Bills · Rent · EMI · Education · Travel · Salary · Freelance · Investment · Other

---

## All Transactions Page

- All accounts combined, sorted by date + time descending
- Grouped by calendar date with daily subtotals
- Search by description, category, or account name
- Filter: All · Expense · Income · Transfer
- **Import / Export buttons** at top of page

---

## Dashboard

- Net worth (real accounts only)
- People strip: total owed to you + total you owe
- Monthly income / expense / savings stats
- Grouped account overview with per-group sums
- Top 5 spending categories
- 8 most recent transactions

---

## Reports

- **Credit card billing cycles** — spend, utilization, top categories, days left
- **People summary** — who owes you, who you owe, settled
- **Monthly per-account P&L** — income, expense, net, transaction count

---

## 📧 Email / SMS Bot Tab

Paste any bank SMS or email text → AI extracts transactions → review → save.

- Requires Anthropic API key (`console.anthropic.com` — free credits on signup)
- ~₹0.10–0.50 per extraction run
- Works with HDFC, SBI, ICICI, Axis, UPI alerts, Amazon, Zomato, Airtel, etc.

---

## Settings ⚙

- **Recalculate All Balances** — fix any balance drift by replaying all transactions
- **Copy Login Link** — one-tap link to connect on any new device
- **Import / Export Transactions** — shortcut to All Transactions tab
- **Sign Out**

---

## Database Schema

```sql
create table accounts (
  id           uuid default gen_random_uuid() primary key,
  user_id      uuid references auth.users(id) on delete cascade not null,
  name         text not null,
  type         text not null,  -- bank|credit_card|savings|cash|investment|person
  balance      numeric default 0,
  currency     text default 'INR',
  billing_day  integer,
  credit_limit numeric,
  color        text default '#f59e0b',
  created_at   timestamptz default now()
);

create table transactions (
  id            uuid default gen_random_uuid() primary key,
  user_id       uuid references auth.users(id) on delete cascade not null,
  account_id    uuid references accounts(id) on delete cascade,
  amount        numeric not null,
  type          text not null,  -- expense|income|transfer
  category      text default 'Other',
  description   text default '',
  txn_at        timestamptz not null default now(),
  to_account_id uuid references accounts(id) on delete set null,
  created_at    timestamptz default now()
);

alter table accounts    enable row level security;
alter table transactions enable row level security;
create policy "own_accounts"     on accounts     for all using (auth.uid() = user_id) with check (auth.uid() = user_id);
create policy "own_transactions" on transactions  for all using (auth.uid() = user_id) with check (auth.uid() = user_id);
```

---

## Deployment — GitHub Pages

```
your-repo/
├── index.html    ← finledger.html renamed
└── README.md
```

Settings → Pages → Source: main → `/root` → done. No build step.

---

## Cost

| Component | Cost |
|---|---|
| Supabase DB + Auth | Free (500MB, 2 projects) |
| GitHub Pages | Free |
| SheetJS (Excel) | Free (open source) |
| Tailwind v4 CDN | Free |
| Email Bot (Anthropic API) | ~₹0.10–0.50 per run |

---

## Automation — Google Apps Script

`FinLedger_AppScript.gs` — daily Gmail scanning, free with Gemini 1.5 Flash AI.  
Transactions appear in Google Sheet → approve → save to Supabase. Total cost: ₹0.

---

*FinLedger v3.1 · Supabase + Vanilla JS · GitHub Pages*


Personal finance tracker — single HTML file, no build step, runs on GitHub Pages.

**Stack:** Vanilla JS · Supabase (DB + Auth) · DM Sans / Syne / JetBrains Mono · Tailwind v4 CDN

---

## Quick Start

1. Create a free project at [supabase.com](https://supabase.com)
2. Open FinLedger → enter your Supabase URL + Anon Key
3. Run the SQL schema (shown inside the app) in Supabase → SQL Editor
4. Sign up with email + password → done

---

## Authentication

- Email + password login via Supabase Auth
- Session persists across reloads — no re-login needed
- Every account and transaction is private to your user
- Sign Out available in Settings ⚙

---

## Account Types

| Type | Icon | Balance Logic |
|---|---|---|
| Bank Account | 🏦 | Real cumulative balance |
| Credit Card | 💳 | Balance + billing cycle tracking |
| Savings | 🏆 | Real cumulative balance |
| Cash / Wallet | 💵 | Real cumulative balance |
| Investment | 📈 | Real cumulative balance |
| Person | 🤝 | Positive = they owe you · Negative = you owe them |

### Person Account
Tracks money lent and borrowed from individuals.

- **Lent / Paid for them** (income type) → increases what they owe you
- **Received / They repaid** (expense type) → reduces what they owe you
- Transaction form labels update automatically when a Person account is selected
- Use Transfer transactions to move cash between your bank and a person simultaneously

---

## Accounts Page — Grouped View

Accounts are organized into groups. Each group heading shows a relevant summary:

- **Credit Cards** → total billing cycle spend across all cards
- **Bank / Savings / Cash / Investment** → sum of real balances
- **People** → net position (owed to you vs you owe)

Individual account cards show:
- Current balance (real) or lend/owe status for persons
- Monthly in/out (bank, savings, cash)
- Billing cycle spend + credit utilization bar + days until due (credit cards)
- Month lent / received back (person accounts)

---

## Hybrid Balance System

Two balance modes run in parallel depending on account type:

**Credit Cards**
- Tracked per billing cycle, not per calendar month
- Billing day configurable (e.g. day 5 = cycle runs 6th prev month → 5th this month)
- Cycle navigation: ‹ Prev / Next › in account detail
- Group heading and reports always show current cycle spend

**All Other Accounts (including Person)**
- Tracked by calendar month using the header month picker
- Real running balance maintained at all times

---

## Transactions

- Types: Expense · Income · Transfer
- Every transaction stores **date + time** (`txn_at` timestamptz)
- Tap any row to expand → Edit or Delete inline
- Balance auto-updates on add, edit, and delete
- Transfer between any two accounts (including person accounts)

### Categories
Food · Grocery · Transport · Fuel · Shopping · Health · Entertainment · Bills · Rent · EMI · Education · Travel · Salary · Freelance · Investment · Other

---

## All Transactions Page

- All accounts combined, sorted by date + time descending
- Grouped by calendar date with daily income/expense subtotals
- Search by description, category, or account name
- Filter by type: All · Expense · Income · Transfer

---

## Dashboard

- Net worth (real accounts only — person accounts excluded)
- People summary strip: total owed to you + total you owe
- Monthly income / expense / savings stats
- Grouped account overview with per-group sums
- Top 5 spending categories with progress bars
- 8 most recent transactions

---

## Reports

- **Credit card billing cycles** — cycle date range, spend, utilization bar, top categories, days left
- **People summary** — who owes you, who you owe, who is settled
- **Monthly per-account P&L** — income, expense, net, transaction count

---

## 📧 Email Bot Tab

Paste any bank SMS or email text → AI extracts transactions → review → save to Supabase.

- Requires an Anthropic API key (`console.anthropic.com` — free credits on signup)
- ~₹0.10–0.50 per extraction run
- Extracts: amount, merchant, type, category, date, time
- Full review screen: edit every field before saving
- Works with HDFC, SBI, ICICI, Axis, Kotak, UPI alerts, Amazon, Zomato, Swiggy, Airtel, etc.

---

## Settings

- **Recalculate All Balances** — replays all transactions from scratch to fix any drift
- **Sign Out**

---

## Database Schema (Supabase)

```sql
create table accounts (
  id           uuid default gen_random_uuid() primary key,
  user_id      uuid references auth.users(id) on delete cascade not null,
  name         text not null,
  type         text not null,          -- bank | credit_card | savings | cash | investment | person
  balance      numeric default 0,
  currency     text default 'INR',
  billing_day  integer,                -- credit cards only (1–28)
  credit_limit numeric,                -- credit cards only
  color        text default '#f59e0b',
  created_at   timestamptz default now()
);

create table transactions (
  id            uuid default gen_random_uuid() primary key,
  user_id       uuid references auth.users(id) on delete cascade not null,
  account_id    uuid references accounts(id) on delete cascade,
  amount        numeric not null,
  type          text not null,         -- expense | income | transfer
  category      text default 'Other',
  description   text default '',
  txn_at        timestamptz not null default now(),
  to_account_id uuid references accounts(id) on delete set null,
  created_at    timestamptz default now()
);

-- Row Level Security
alter table accounts    enable row level security;
alter table transactions enable row level security;
create policy "own_accounts"     on accounts     for all using (auth.uid() = user_id) with check (auth.uid() = user_id);
create policy "own_transactions" on transactions  for all using (auth.uid() = user_id) with check (auth.uid() = user_id);
```

### Upgrading from v2
```sql
alter table accounts    add column if not exists user_id uuid references auth.users(id) on delete cascade;
alter table transactions add column if not exists user_id uuid references auth.users(id) on delete cascade;
drop policy if exists "all_accounts"     on accounts;
drop policy if exists "all_transactions" on transactions;
-- then create the policies above
```

---

## Deployment — GitHub Pages

1. Put `finledger.html` in your repo root (rename to `index.html` if needed)
2. Settings → Pages → Source: main branch → `/root`
3. Done — no build, no Node, no config files needed

---

## Cost

| Component | Cost |
|---|---|
| Supabase (DB + Auth) | Free up to 500MB, 2 projects |
| GitHub Pages | Free |
| Tailwind v4 CDN | Free (open source) |
| Supabase JS CDN | Free (open source) |
| Email Bot (Anthropic API) | ~₹0.10–0.50 per run |

Everything except the optional Email Bot is completely free.

---

## Automation — Google Apps Script

A companion `FinLedger_AppScript.gs` file automates daily Gmail scanning:

- Runs every morning at a configured time (no manual action)
- Gemini 1.5 Flash AI extracts transactions (free — 1500 req/day)
- New rows appear in Google Sheet with status **Pending**
- You review, mark rows **Approved**, click menu → **Save to Supabase**
- Email notification sent when new transactions are found

**Cost: ₹0** — Apps Script, Gemini free tier, Google Sheets, and Supabase are all free.

---

*FinLedger v3 · Built with Supabase + Vanilla JS · Deployed on GitHub Pages*
