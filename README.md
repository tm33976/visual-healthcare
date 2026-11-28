# Visual Healthcare

Visual Healthcare is a patient health dashboard where you can book doctor appointments, follow them on a calendar, keep a health diary with photos, and find hospitals, clinics, doctors and pharmacies near an Indian PIN code. It is a React and TypeScript single page app. Supabase handles accounts, the Postgres database (with row level security, so each user can only reach their own rows) and photo storage, and two small Vercel functions fetch the Find Care data from OpenStreetMap.

**Live demo:** [visual-health-overview-main.vercel.app](https://visual-health-overview-main.vercel.app/)

To look around without an account, open the demo and click **Open as Guest** on the login page. Guest appointments are kept only in your browser. To try the health diary and save appointments to an account, click **Sign up** under the login form and create one.

## Screenshots

Taken from the live demo in guest mode on 28 Nov 2026.

![Dashboard in guest mode on a desktop screen, light theme](docs/screenshots/dashboard_desktop.png)

![Booking an appointment from the Calendar page](docs/screenshots/booking_desktop.png)

<p>
  <img src="docs/screenshots/find_care_mobile.png" alt="Find Care results for PIN code 560034 on a 390 px wide phone, dark theme" width="270">
  &nbsp;&nbsp;
  <img src="docs/screenshots/menu_mobile.png" alt="The sidebar opened as a menu on a 390 px wide phone, dark theme" width="270">
</p>

## Features

### Accounts and guest mode

* Sign up with a username, email and password, then log in and log out. Accounts use Supabase Auth.
* Usernames must be 3 to 20 characters (letters, numbers, dots, underscores or hyphens) and unique. A signed in user who has no username yet is asked to choose one.
* **Forgot Password?** on the login form sends a password reset email, and Settings has a **Change Password** dialog for signed in users.
* Every page except the login page needs a session or guest mode, and anyone else is sent to `/auth`.
* **Open as Guest** works without an account. Guest appointments are stored in the browser's localStorage, and the History page offers guests a **Clear All Data** button.

### Appointments

* Book from the Calendar page: click a day, choose one of four sample doctors and one of twelve half hour slots (09:00 AM to 11:30 AM and 02:00 PM to 04:30 PM), and add notes if you like. The date field does not accept dates before today.
* Signed in users' appointments are saved in the Supabase `appointments` table. Guest appointments stay in the browser.
* Appointments appear on the Appointments page (upcoming ones, in date and time order), on the Calendar (up to three per day, with a count of any more), in History (all of them), in Statistics (counts and the five latest by date) and in the header's bell menu (the next five).

### Health diary (signed in users)

* Create, edit and delete entries with a title of up to 60 characters, notes and an optional photo.
* Photos are uploaded to the `diary_images` Supabase Storage bucket, in a folder named after your user id. Deleting an entry also deletes its photo.

### Find Care

* Enter a six digit Indian PIN code to list hospitals, clinics, doctors and pharmacies within 6 km, nearest first.
* Filter by type, and see each place's distance, plus its address and opening hours when they are listed. Call a listed phone number, open the website, or get driving directions in Google Maps.
* The emergency numbers 102 (ambulance), 108 (emergency response) and 112 (all emergencies) are always shown as tap to call links.

### Across the app

* Light and dark themes. The toggle in the header remembers your choice, and until you pick one the app follows your system setting.
* On small screens the sidebar becomes a menu that slides in when you tap the menu button in the header.
* In Settings, signed in users can save their first and last name, which is stored as their username and shown in the header, and change their password.

The dashboard cards and the Tests, Tips, Support and Chat pages show sample content. See [Known limitations](#known-limitations).

## Tech stack

| Area | Tools |
| --- | --- |
| Frontend | React 18, TypeScript, Vite 5 with the SWC React plugin, React Router 6 |
| UI | Tailwind CSS 3, shadcn/ui components built on Radix UI, `lucide-react` icons |
| Backend | Supabase Auth, Postgres with row level security, and Storage, through `@supabase/supabase-js` 2 |
| Serverless | Two Vercel Node.js functions in `api/` |
| Map data | OpenStreetMap, through Nominatim and the Overpass API |
| Hosting | Vercel |
| Tooling | ESLint 9 with `typescript-eslint`, PostCSS and Autoprefixer |

## Architecture

```mermaid
flowchart LR
    App["React app in the browser"]
    Auth["Supabase Auth"]
    DB[("Supabase Postgres<br/>with row level security")]
    Store["Supabase Storage<br/>diary_images bucket"]
    Geo["Vercel function<br/>api/geocode.js"]
    Ovp["Vercel function<br/>api/overpass.js"]
    Nom["Nominatim"]
    Over["Overpass API mirrors"]

    App -->|"accounts and sessions"| Auth
    App -->|"profiles, appointments, diary entries"| DB
    App -->|"diary photos"| Store
    App -->|"PIN code"| Geo
    App -->|"facility query"| Ovp
    Geo --> Nom
    Ovp --> Over
```

### Frontend

* `src/App.tsx` defines the routes. `/auth` is public, and every other route is wrapped in `AuthGuard` and the shared `Layout` (header, sidebar and a scrolling content area).
* `AuthGuard` listens for Supabase auth changes, lets guest sessions through, sends everyone else to `/auth`, and opens the username dialog for a signed in user without a `profiles` row.
* `src/utils/appointments.ts` decides where appointments live: localStorage for guests, the `appointments` table for signed in users.
* `src/integrations/supabase/client.ts` creates the Supabase client from two Vite environment variables and keeps the session in localStorage with automatic token refresh. The table types sit next to it in `types.ts`.
* `vercel.json` rewrites every path outside `/api/` to `index.html`, so links such as `/find-care` open directly.

### Supabase

* **Auth:** email and password accounts. Sign up confirmation links point back to the site root, and password reset emails link back to `/auth`.
* **Postgres:** three tables in the `public` schema, all with row level security turned on. The browser queries the database directly with the anon key and the user's session, and the policies limit every query to the signed in user's own rows.
* **Storage:** a public bucket named `diary_images`. Each user's photos are stored in a folder named after their user id (`<user id>/<random uuid>.<extension>`), and a storage policy only lets a user add, change or delete files inside their own folder.

### Data model

| Table | Key columns | Security rules |
| --- | --- | --- |
| `profiles` | `id` uuid, primary key, references `auth.users` and is deleted with the user; `username` text, unique, required | Row level security on. A user can select, insert and update only the row whose `id` is their user id. There is no delete policy. |
| `appointments` | `id` uuid, default `gen_random_uuid()`; `user_id` references `auth.users` and is deleted with the user; `doctor`, `specialty`, `date` (date), `time` (text such as `10:00 AM`), `status`, `notes`, `created_at` | Row level security on. A user can select, insert, update and delete only rows whose `user_id` is their user id. |
| `diary_entries` | `id` uuid, default `gen_random_uuid()`; `user_id` uuid, indexed, no foreign key; `title`, `content`, `image_url`, `created_at`, `updated_at` | Row level security on. A user can select, insert, update and delete only rows whose `user_id` is their user id. |
| Storage bucket `diary_images` (public) | Objects named `<user id>/<random uuid>.<extension>` | Anyone can read. Uploads, changes and deletes need the first 36 characters of the object name to equal the user's id (the service role is also allowed). |

### Where Find Care's data comes from

Find Care uses free OpenStreetMap services that need no API key. The browser calls two Vercel functions in `api/` rather than the services themselves, because Nominatim's usage policy asks for an identifying `User-Agent` header, which a web page cannot set, and the public Overpass servers send their rate limit errors without CORS headers.

1. **PIN code to location.** `GET /api/geocode?pin=560001` checks the PIN format (six digits, starting with 1 to 8) and asks [Nominatim](https://nominatim.org/) for that postal code in India. Answers are cached at the Vercel edge for a day.
2. **Places nearby.** `POST /api/overpass` forwards an [Overpass API](https://wiki.openstreetmap.org/wiki/Overpass_API) query for places tagged `amenity=hospital`, `clinic`, `doctors` or `pharmacy` within 6 km, mapped as points or areas, with at most 600 results. It tries `overpass-api.de`, then `overpass.kumi.systems`, then `maps.mail.ru`, with a 25 second timeout each, and returns a "busy" error if all three fail.
3. **In the browser.** `src/lib/findCare.ts` keeps the places that have a name, works out the straight line distance from the PIN code's centre, sorts them nearest first, and caches the location and the results in localStorage for 24 hours.

Facility data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the Open Database License. Listings can be incomplete or out of date.

## Project structure

```text
api/
  geocode.js              PIN code to coordinates through Nominatim
  overpass.js             facility search through the Overpass mirrors
public/                   favicon, placeholder image, robots.txt
src/
  App.tsx                 routes
  main.tsx                entry point
  components/             app components; ui/ holds the shadcn/ui primitives
  data/                   sample data for the dashboard cards, and the sidebar links
  hooks/                  toast and screen width hooks
  integrations/supabase/
    client.ts             Supabase client, reads the environment variables
    types.ts              table types
  lib/findCare.ts         Find Care lookups, distance sorting and caching
  pages/                  one component per route
  utils/appointments.ts   appointment storage for guests and signed in users
.env.example              the two environment variables the app reads
vercel.json               sends app routes to index.html
vite.config.ts            dev server on port 8080, @ alias for src/
```

## Getting started

### Prerequisites

* Node.js 18 or newer, with npm
* A Supabase project (see [Set up your own Supabase project](#set-up-your-own-supabase-project))
* For Find Care on your machine, or to deploy: the [Vercel CLI](https://vercel.com/docs/cli) and a Vercel account

### Clone and install

```bash
git clone https://github.com/tm33976/visual-healthcare.git
cd visual-healthcare
npm install
```

### Environment variables

Copy the example file and fill in your Supabase project's values:

```bash
cp .env.example .env
```

| Variable | Value |
| --- | --- |
| `VITE_SUPABASE_URL` | Your project URL, such as `https://your-project.supabase.co` |
| `VITE_SUPABASE_ANON_KEY` | Your project's anon (public) API key |

Both values are in your Supabase project's settings. `src/integrations/supabase/client.ts` reads exactly these two names and throws an error at startup if either is missing. Vite builds them into the JavaScript that the browser downloads, which is expected for the anon key: it is public by design, and the row level security policies are what protect the data. Never put the `service_role` key in these variables.

### Set up your own Supabase project

1. Create a project in the [Supabase dashboard](https://supabase.com/dashboard).
2. Open the SQL Editor and run the four migrations below, in order. They create the `profiles`, `appointments` and `diary_entries` tables with their row level security policies, and the public `diary_images` storage bucket with its two storage policies.
3. In Authentication, make sure the Email provider is enabled. Under URL Configuration, set the Site URL to where the app runs (such as `http://localhost:8080` or your Vercel URL), and add the same address followed by `/auth` to the redirect URLs so that password reset links come back to the app.
4. Decide whether new users must confirm their email. With confirmation off, signing up logs the user straight in. With it on, the app asks them to check their inbox, and they choose their username when they first sign in.

The SQL files lived in `supabase/migrations/` until commit [`5c8c1a0`](https://github.com/tm33976/visual-healthcare/commit/5c8c1a0) removed them from the repository. They are reproduced below exactly as they were in [the last commit that had them](https://github.com/tm33976/visual-healthcare/tree/3edbd2562f746acdde45fc4448cb5470b65247e3/supabase/migrations).

<details>
<summary><strong>Schema SQL: the four migration files</strong></summary>

**1. Profiles:** `20250615131939-f2fc4483-6455-4b26-8503-c75c52ab6156.sql`

```sql

-- 1. Create public.profiles table (if doesn't exist yet)
CREATE TABLE IF NOT EXISTS public.profiles (
  id uuid PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  username TEXT NOT NULL UNIQUE
);

-- 2. Enforce that every row must have a username (NOT NULL, UNIQUE above already handles this)
-- 3. Enable Row Level Security so users can only access their own profile
ALTER TABLE public.profiles ENABLE ROW LEVEL SECURITY;

-- 4. Allow users to select their own profile
CREATE POLICY "Users can view their own profile" 
  ON public.profiles 
  FOR SELECT 
  USING (auth.uid() = id);

-- 5. Allow users to insert their own profile
CREATE POLICY "Users can create their own profile"
  ON public.profiles
  FOR INSERT
  WITH CHECK (auth.uid() = id);

-- 6. Allow users to update their own profile
CREATE POLICY "Users can update their own profile"
  ON public.profiles
  FOR UPDATE
  USING (auth.uid() = id);
```

**2. Appointments:** `20250615152728-791832b3-2d5f-41d1-b54d-6b03ad9b33f0.sql`

```sql

-- Create table for appointments (covers future and history)
CREATE TABLE public.appointments (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id uuid NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  doctor text NOT NULL,
  specialty text NOT NULL,
  date date NOT NULL,
  time text NOT NULL,
  status text NOT NULL,
  notes text,
  created_at timestamp with time zone DEFAULT now() NOT NULL
);

-- Enable Row Level Security
ALTER TABLE public.appointments ENABLE ROW LEVEL SECURITY;

-- Only the authenticated user can fetch their own appointments
CREATE POLICY "Users can view their own appointments"
  ON public.appointments
  FOR SELECT
  USING (user_id = auth.uid());

-- Only the authenticated user can insert their own appointment
CREATE POLICY "Users can insert their own appointments"
  ON public.appointments
  FOR INSERT
  WITH CHECK (user_id = auth.uid());

-- Only the authenticated user can update their own appointments
CREATE POLICY "Users can update their own appointments"
  ON public.appointments
  FOR UPDATE
  USING (user_id = auth.uid());

-- Only the authenticated user can delete their own appointments
CREATE POLICY "Users can delete their own appointments"
  ON public.appointments
  FOR DELETE
  USING (user_id = auth.uid());
```

**3. Storage bucket for diary photos:** `20250615172527-a0b2bbba-8bab-4d1d-a830-1e36e18268f8.sql`

```sql

-- Create the public diary_images storage bucket for diary entry images
insert into storage.buckets (id, name, public)
values ('diary_images', 'diary_images', true)
on conflict (id) do nothing;

-- Allow all users to read images from the bucket for rendering
create policy "Anyone can read diary images"
  on storage.objects
  for select
  using (bucket_id = 'diary_images');

-- Allow users to upload/update/delete ONLY their own images inside diary_images bucket (by file path prefix)
create policy "Users can manage their own diary images"
  on storage.objects
  for all
  using (
    bucket_id = 'diary_images'
    and (
      auth.uid()::text = left(name, 36) -- assuming UUID is used as prefix for each user's images
      or auth.role() = 'service_role'
    )
  );
```

**4. Diary entries:** `20250615173614-4e204a04-cd7f-444d-bd8c-38f35d6fe57b.sql`

```sql

-- Create the diary_entries table
create table public.diary_entries (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null,
  title text not null,
  content text,
  image_url text,
  created_at timestamp with time zone not null default now(),
  updated_at timestamp with time zone not null default now()
);

-- Index for efficient user-specific lookups
create index on public.diary_entries (user_id);

-- Enable Row Level Security
alter table public.diary_entries enable row level security;

-- Allow users to view their own diary entries
create policy "Users can view their own diary entries"
  on public.diary_entries
  for select
  using (auth.uid() = user_id);

-- Allow users to insert their own diary entries
create policy "Users can insert their own diary entries"
  on public.diary_entries
  for insert
  with check (auth.uid() = user_id);

-- Allow users to update their own diary entries
create policy "Users can update their own diary entries"
  on public.diary_entries
  for update
  using (auth.uid() = user_id);

-- Allow users to delete their own diary entries
create policy "Users can delete their own diary entries"
  on public.diary_entries
  for delete
  using (auth.uid() = user_id);
```

</details>

If your project does not let the SQL Editor create policies on `storage.objects`, create the public `diary_images` bucket and the same two policies from the Storage section of the dashboard instead.

### Run locally

```bash
npm run dev
```

The app opens at http://localhost:8080.

`npm run dev` does not run the serverless functions in `api/`, so Find Care searches fail under it. To use Find Care on your machine, run the app through the Vercel CLI, which serves `api/` alongside the Vite dev server:

```bash
npm install -g vercel
vercel dev
```

The first run asks you to log in and link the folder to a Vercel project.

### Build

```bash
npm run build      # production build in dist/
npm run preview    # serve dist/ locally
```

### Deploy to Vercel

1. Import the GitHub repository in Vercel. Vercel detects Vite, runs the build and serves the `dist` folder.
2. Under Project Settings, Environment Variables, add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`. Vite reads them at build time, so redeploy after changing them.
3. Deploy. The files in `api/` become serverless functions, and `vercel.json` sends every other path to `index.html`.
4. Add the deployed URL to the Site URL and redirect URLs in your Supabase Auth settings.

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the Vite dev server on port 8080 |
| `npm run build` | Builds the production bundle into `dist/` |
| `npm run build:dev` | Builds with Vite's development mode |
| `npm run preview` | Serves the built `dist/` folder locally |
| `npm run lint` | Runs ESLint over the project |

## Known limitations

* **Find Care can be slow.** In tests in November 2026 a first search for a PIN code took about 40 seconds, because it queries free public Overpass servers. When they are busy, the search fails with "The map service is busy right now. Wait a few seconds and search again." Results are then cached in your browser for 24 hours, so repeat searches for the same PIN code load straight from the cache.
* **Find Care lists at most 600 places,** so a dense city area may not show everything within 6 km, and OpenStreetMap coverage is thinner in smaller towns.
* **Booking is a demo flow.** The four doctors and the time slots are a fixed list, bookings are not checked against each other, every booking is saved as Confirmed, and appointments cannot be edited or cancelled in the app.
* **Sample content.** The dashboard cards (health status, the month card, the upcoming schedule and the activity chart) and the Tests and Tips pages use fixed sample data. The Support page's phone number and email address are placeholders, and the Support and Chat conversations reply with scripted messages.
* **Some settings stay in the browser.** The email, phone and photo fields, the notification switches and the two factor switch in Settings are saved only in your browser. They do not change your account, send notifications or turn on two factor sign in.
* **The search box in the header** is not connected to anything yet.
* **Guests** keep their appointments in one browser only, and cannot use the diary or edit their profile.
* **Diary photos are public by URL.** The bucket is public, so anyone who has a photo's link can open it.

## Author

**Tushar Mishra**

* GitHub: [tm33976](https://github.com/tm33976)
* LinkedIn: [Tushar Mishra](https://www.linkedin.com/in/tushar-mishra-5253ab311/)
