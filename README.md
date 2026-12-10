# Nomis: Erasmus+ travel, grant and mobility platform

Next.js 14 (App Router) · TypeScript · Prisma 5.22.0 · Supabase Postgres + Storage · Tailwind · Zod

## Run it locally

```bash
cd /Users/macbookair/Desktop/Projects/Nomis      # or wherever you unzip this
npm install
cp .env.example .env                              # then fill in the values (see below)
npx prisma db push                                # create tables in Supabase (read the migration guide first)
npx prisma db seed                                # demo accounts, 2 trips
npm run dev                                       # http://localhost:3000
```

Demo logins (password `Nomis2026!`): `student@nomis.demo`, `organizer@nomis.demo`.

## Environment (`.env`)

| Variable | Notes |
| --- | --- |
| `DATABASE_URL` | Supabase pooled connection (port 6543, `?pgbouncer=true`) |
| `DIRECT_URL` | Supabase direct connection (port 5432). Prisma uses it for `db push` |
| `AUTH_SECRET` | Required. `openssl rand -base64 32` |
| `NEXT_PUBLIC_SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` | Optional. If either is empty, uploads are saved to `public/uploads/` |
| `SUPABASE_BUCKET` | Defaults to `nomis-documents`. Created automatically (public) on first upload |

## Migration / sync guide (read before `db push`)

The schema in `prisma/schema.prisma` is the one from your spec, plus **one optional column**: `User.defaultCity` (for the profile's default departure city). Delete that line and the profile field if you'd rather not add it.

Your Supabase database may already have `User`, `Trip`, `RouteSegment` and `Document` tables from an earlier schema, so `db push` could try to reshape them. Do this in order:

1. **Back up**: Supabase dashboard, Database, Backups (or `pg_dump "$DIRECT_URL" > backup.sql`).
2. **Preview the SQL** without touching anything:
   ```bash
   npx prisma migrate diff --from-url "$DIRECT_URL" --to-schema-datamodel prisma/schema.prisma --script
   ```
3. **Read the output.**
   - Only `CREATE` / `ADD COLUMN` statements: run `npx prisma db push`.
   - `DROP`, `ALTER ... TYPE`, or renamed enums: stop. Either rename fields in the schema to match your existing columns, or point `DATABASE_URL` / `DIRECT_URL` at a fresh Supabase project or a new Postgres schema (`?schema=nomis`). `db push` refuses destructive changes unless you pass `--accept-data-loss`; don't.
4. Run `npx prisma db seed`. Re-running it only resets the demo student's trips.

## How it works

- **Auth**: bcrypt-hashed passwords, signed JWT in an httpOnly cookie. `middleware.ts` guards `/dashboard`, `/organizer`, `/profile` and `/report`. Students only ever query their own rows; organizers can read all trips and review documents but cannot edit a student's trip.
- **Grant engine** (`lib/grantCalculator.ts`): the seven distance bands, a Haversine estimator over 47 preset cities (Yerevan, Vienna, Berlin and more) with manual km override, and green-travel detection (more than 50% of segments by train, bus or carpool). `grantAmount` is always computed on the server.
- **Budget sync**: every segment create/update/delete runs in `prisma.$transaction` and rewrites `Trip.totalSpent` from the sum of segment costs.
- **Documents**: creating a trip adds a four-item checklist (boarding passes, tickets, invoices, Youthpass) as `REQUIRED`. Uploading moves one to `PENDING`; organizers approve or reject with an optional note; a rejected document can be replaced and goes back to review. Approved documents are locked.
- **Reports**: CSV at `/api/trips/[id]/report`, printable page at `/report/[id]` (browser Print, then Save as PDF).

## Things to know

- **Segment order** follows departure time. The schema has no position column, so drag-to-reorder isn't offered. Add `position Int` to `RouteSegment` if you want manual ordering.
- **Anyone can register as `ORGANIZER`** because the spec asks for a role picker. Before real use, gate that role behind an invite code or admin approval.
- **Uploaded files are public by unguessable URL** (public Supabase bucket, or `public/uploads` locally). For sensitive documents, switch to a private bucket and signed URLs. Local `public/uploads` also won't persist on serverless hosts like Vercel, so set the Supabase keys there.
- Remove the demo credentials hint from `app/login/page.tsx` before deploying.
# nomis
