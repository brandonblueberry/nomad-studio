# Nomad Studio

A calm, all-in-one road trip planner and car-camping conversion studio, built for a 2013 Honda Civic LX sedan.

**Live site:** https://brandonblueberry.github.io/nomad-studio/

## What's inside

| App | What it does |
| --- | --- |
| Trip planner | Map with routing, stops (double-click to add), drive times, BLM / USFS / MVUM land layers, free-camping leads |
| Trips | Every saved trip, with filter, backup and restore |
| Camping | Camp Scout scoring and free camping options |
| Field kit | Safety check-ins, daily living supplies, weather and closures |
| Budget | Fuel and cost estimates for the current route |
| Car studio | Interactive 3D Civic with an adjustable plywood bed, storage bays and trunk shelving, cost estimates and a measurement checklist |
| Settings | Account, map provider, features, data and shortcuts |

## Accounts

Anyone with the link can create a free account with an email and password. Trips and car designs sync to their account, so they open on any computer. Without an account, everything saves in the browser.

Accounts run on [Supabase](https://supabase.com)'s free plan. The site only holds the public project key; row-level security keeps each person's data private to them.

**User list in Excel:** sign in as the admin (brandonfrinzi@gmail.com), open **Settings → People using Nomad Studio**, and click **Download users.xlsx**. The list is not stored in this repository because the repository is public.

### Setting up your own copy

1. Create a free Supabase project.
2. In the SQL editor, run [`supabase-setup.sql`](supabase-setup.sql). Change the admin email in it first.
3. In **Authentication → Sign In / Providers → Email**, turn off **Confirm email**. Supabase's free email service only reaches project members, so confirmation emails would not reach other people.
4. Put your project URL and publishable (anon) key into the `CFG` line in `index.html`.

## Running it

It is a single HTML file. Open `index.html` in Chrome, or use the live site. Maps, routing, fonts, the 3D library and accounts load from CDNs and need an internet connection.

## Keyboard shortcuts

- `⌘K` search apps, trips and field kit sections
- `⌥1`–`⌥8` jump to an app
- `Esc` go home
- Car studio: `1`–`6` camera views, `R` reset

## Important

Interior dimensions in the car studio are estimates, not Honda specifications. Verify every measurement in the car before cutting wood. Map layers show land ownership, not permission to camp.
