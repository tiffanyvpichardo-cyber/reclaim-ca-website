# Reclaim CA — public website

This is the **public front door** for Reclaim CA (the site your future clients see).
It is completely separate from your internal dashboard. A visitor reads about the
service and submits the "Start my claim" form; you receive their details.

It's a single `index.html` file — no build step, no backend, no API keys.

## How to put it online (same flow you already know)
1. On GitHub, create a **new** repository called `reclaim-ca-website` (public).
2. Open it, click **uploading an existing file**, and drag in `index.html` and
   `netlify.toml`. Commit.
3. In Netlify: **Add new site → Import an existing project → GitHub →** pick
   `reclaim-ca-website`. There is **no build command** and the publish directory
   is `.` (the netlify.toml already sets this). Click **Deploy**.
4. Your dashboard already uses the name `reclaimca`, so name this site something
   like **`reclaimca-site`** for now. When you point your domain (next step) it
   won't matter what the Netlify name is.
5. **Point reclaimca.com at THIS site** (not the dashboard): Site configuration →
   Domain management → add `reclaimca.com`, then follow Netlify's DNS instructions
   at your registrar.

## Where do form submissions go?
When someone submits "Start my claim", Netlify captures it automatically.
- See them: your site in Netlify → **Forms** tab → **claim-intake**.
- Get emailed each time: **Site configuration → Forms → Form notifications →
  Add notification → Email notification →** enter your email address.

(The free Netlify plan includes 100 form submissions/month.)

## Editing the words later
Open `index.html` in any text editor. The headline, steps, FAQ answers, fee text,
and the footer disclaimer are all plain text inside the page — search for the
words you want to change. Keep the compliance/disclaimer text in the footer; it's
there for a reason (it states the 10% legal cap and that people can also file free
with the state).

## Contact email
The site currently shows `hello@reclaimca.com`. Change it to whatever address you
want (search the file for `hello@reclaimca.com`).
