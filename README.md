# ShareNest — web prototype

Static site. No build step, no Node.js, no npm. Open `index.html` or serve the
folder and it runs.

```
python3 -m http.server 8000
# → http://localhost:8000
```

## Files

| File | What it does |
|---|---|
| `index.html` | Page shell, fonts, script order |
| `themes.css` | **The brand palette** — Moonlight Blue tokens, single source of truth |
| `styles.css` | Full interface styling, reads only from the tokens above |
| `app.js` | Views, state, interactions (vanilla JS) |
| `icons.js` | Inline SVG icon set |
| `data.js` | Local demo requests + loans (fallback when Supabase is not configured) |
| `config.js` | **Your Supabase URL + anon key go here** |
| `supabaseClient.js` | Creates the client, falls back to demo data safely |
| `schema.sql` | Table, RLS policies and seed rows for Supabase |
| `logo.png`, `logo-mark.png`, `favicon.png` | Brand assets (transparent PNG) |

## Branding

Product name is **ShareNest**. Tagline: *Nurturing community*.

One theme only — **Moonlight Blue**, sampled from the ShareNest reference sky:

| Token | Value | Used for |
|---|---|---|
| `--night-900` | `#01032a` | Deep night, hero top |
| `--night-500` | `#0b1f72` | Hero mid, dark panels |
| `--royal-400` | `#1144b9` | `--primary` — buttons, links, active nav |
| `--royal-500` | `#0d34a4` | `--primary-hover` |
| `--azure-300` | `#3b98e5` | Focus ring, accents, glow |
| `--moon-200` | `#89bae5` | Hero highlight text |

To rebrand, edit `themes.css` only. Nothing else hard-codes a colour.

Type: **Fraunces** (italic serif) for display headings, **Plus Jakarta Sans**
for UI text.

## Connecting Supabase

1. Create a project at [supabase.com](https://supabase.com).
2. **SQL Editor → New query** → paste all of `schema.sql` → **Run**.
3. **Project Settings → API** and copy:
   - *Project URL*
   - *anon / publishable* key
4. Paste both into `config.js`:

```js
var SHARENEST_SUPABASE_URL = 'https://xxxxxxxxxxxx.supabase.co';
var SHARENEST_SUPABASE_KEY = 'eyJhbGciOi...';
```

5. Reload the page. Requests now read from and write to Postgres. Open the
   browser console — a warning there means it fell back to demo data.

Use the **anon** key only. The `service_role` key must never ship in
client-side code.

### Before going live

`schema.sql` ships with open demo policies (anyone can read and insert). Once
Supabase Auth is added, replace them with policies scoped to the signed-in user
and their verified community:

```sql
drop policy "Public can create requests" on public.requests;

create policy "Members can create own requests"
  on public.requests for insert to authenticated
  with check (auth.uid() = user_id);
```

That needs a `user_id uuid references auth.users` column on `requests`, plus a
`community_memberships` table to scope reads per community.

## Sign-in gate

The app is behind a login screen. No session → `authPage()` renders instead of
the app shell. Two ways in:

- **Continue with Google** — Supabase OAuth, needs dashboard setup (below).
- **Email me a sign-in link** — magic link, works as soon as the project
  exists, no extra setup.

Signed in, the sidebar shows the account row with a sign-out button, the topbar
avatar shows their initials, and the dashboard greets them by first name.

If `config.js` still has placeholders, or the Supabase CDN can't load, the
screen says so and offers **Continue in demo mode** so the prototype still runs
offline.

### 1. URL configuration (required for both methods)

**Authentication → URL Configuration**

- *Site URL* — where the app really lives, e.g. `https://sharenest.lk`
- *Redirect URLs* — add every origin you open the app from:

```
http://localhost:8000
http://localhost:8000/**
https://sharenest.lk/**
https://sharenest-atp.github.io/**
```

Miss this and Google sends the user back to the wrong place, or the magic link
reports `redirect_to is not allowed`.

### 2. Google provider

Supabase needs a Google OAuth client, created in Google Cloud:

1. [console.cloud.google.com](https://console.cloud.google.com) → **APIs &
   Services → Credentials → Create credentials → OAuth client ID**
2. Type: **Web application**
3. *Authorised JavaScript origins*: `http://localhost:8000`,
   `https://sharenest.lk`
4. *Authorised redirect URI* — exactly this:

```
https://fewarhemiznkrhvagrok.supabase.co/auth/v1/callback
```

5. Copy the **Client ID** and **Client secret**
6. Supabase → **Authentication → Sign In / Providers → Google** → enable, paste
   both, **Save**

You may also have to fill the OAuth consent screen first. While it is in
*Testing*, only accounts listed under *Test users* can sign in.

### 3. Email magic link

On by default. No setup. Supabase's built-in SMTP is **rate limited to a few
messages per hour** — fine for the viva, not for a class demo with 30 people.
For real volume, add your own SMTP under **Project Settings → Authentication →
SMTP Settings**.

### Linking requests to accounts (optional, later)

Right now `requests.created_by` is free text and anyone can insert. To tie rows
to real accounts:

```sql
alter table public.requests
  add column if not exists user_id uuid references auth.users(id);

drop policy "Public can create requests" on public.requests;

create policy "Members can create own requests"
  on public.requests for insert to authenticated
  with check (auth.uid() = user_id);
```

Then send `user_id: session.user.id` in `requestToRow()` in `app.js`.
