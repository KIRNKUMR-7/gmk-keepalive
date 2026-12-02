# gmk-keepalive

Keeps the GMK Billing Supabase project (`odjmzkvsaaqzulrkokdf`) from pausing.

The job in `.github/workflows/supabase-keepalive.yml` calls the database's `gmk_ping`
function **every 2 days** (also on every push, and by hand from
**Actions → Supabase keep-alive → Run workflow**).

- No setup needed: the project URL and the *publishable* key are in the workflow
  (both are public; only the shop login can read data).
- Each run saves `last-ping.txt`, so GitHub never switches the schedule off for inactivity.
- Never put the `sb_secret_...` key in this repository.
- The GMK Billing PC program also pings the database every 6 hours while it is open.
