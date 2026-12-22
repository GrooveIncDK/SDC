# SDC

Website for Sustainable Development Crescent, **www.sustainabledevelopmentcrescent.uk** (set in `CNAME`).

## Structure

Static pages, with server functions in `api/` that use a Neon Postgres database.

- `index.html`: home page, with the Live Projects section and contact form
- `who we are.html`, `trustees.html`, `es.html`, `executive-statement.html`, `privacy.html`: other public pages
- `minutes.html`: template for trustee appointment minutes
- `admin/`: sign-in page and dashboard for project updates
- `api/`: server functions for the contact form, projects and admin
- `lib/`: database connection and admin session code
- `db/`: database schema, migration and first project record
- `css/`, `js/`, `fonts/`, `images/`: site files
- `bat/`: the old PHP form handler, no longer used

The header and footer are repeated in each page, so a change to them is made in every file.

## Hosting

The static pages work on any web host. The contact form, Live Projects and admin pages need the functions in `api/`, which are written for Vercel and do not run on GitHub Pages. Setup steps for Neon, Vercel and DNS are in [MIGRATION.md](MIGRATION.md).

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | Neon pooled connection string |
| `ADMIN_PASSWORD` | Password for the admin pages |
| `ADMIN_SESSION_SECRET` | Random secret that signs the admin session cookie; not the password |

Set these in the Vercel project. `.env.example` explains each one. Never commit the real values.

## Database

Run the files in `db/` in this order: `schema.sql`, `seed-westnile.sql`, `migration-001-admin-cms.sql`.

## Run locally

For the static pages only, from the repo folder:

```
python -m http.server 8000
```

For the pages and functions together, install the packages with `npm install`, put the variables above in a local `.env` file and use the Vercel command-line tool (`vercel dev`).
