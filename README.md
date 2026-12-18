# GharSewa — Room Finder for the Kathmandu Valley

A full-stack room rental platform connecting verified homeowners and customers
across the Kathmandu Valley, built with Next.js 15, TypeScript, Prisma, and
PostgreSQL.

## What's included

- **Full sidebar dashboards per role**, matching the exact structure requested:
  - **Admin**: Overview (customer/homeowner/hostel-owner counts, live rooms,
    pending verification counts), Owner Verification, User Verification,
    Room Approval (all three with Approve/Decline, remarks required on
    decline for Owner Verification and Room Approval), Manage User, Complaint/Report, Profile (read-only details + change password only).
  - **Owner**: Overview (room/booking counts + room preview), Verification
    (two-step: ID type + front/back photo, then a second registration
    document — shows a "verified" state with the submitted documents once
    approved), My Listing (preview + View All + Add Listing button),
    Booking Request (Pending vs Accepted/Cancelled), Profile (edit name,
    email, phone, password).
  - **Customer**: Overview (booking preview), Wishlist, Verification
    (citizenship/NID + front/back photo), Browse Room, My Booking (active +
    history, with cancel), Profile (edit name, email, phone, password).
- **Device photo/document uploads**: room photos and all verification
  documents are uploaded straight from the user's device to Cloudinary —
  no URLs. See "Image uploads" below for the required env vars.
- **Map location picker with address search**: owners drop a pin by clicking
  the map or dragging the marker, and can search an address/area first to
  jump the map there. No coordinates are ever typed in as a URL.
- **Room photo gallery**: the room detail page shows a large image with a
  clickable thumbnail strip for every uploaded photo.
- **Auth**: email/password registration with OTP email verification, JWT
  sessions via NextAuth, role-based access (Customer / Owner / Admin).
- **Homeowner vs Hostel Owner**: owners register as either type and can only
  list categories that match (Homeowners: Room/BK/BKH/Apartment/Full
  Furnished/Office Space — Hostel Owners: Hostel only), enforced server-side.
- **Admin user management**: create users (system password emailed), edit
  a user's email/phone, reset password (new temp password emailed), delete
  users — all from `/dashboard/admin/users`.
- **Forced password reset**: admin-created accounts and password resets must
  set their own password on next login before reaching any dashboard page.
- **Room listings**: categories (Room, BK, BKH, Apartment, Full Furnished,
  Hostel, Office Space), amenities, up to 8 photos per room, admin approval
  before going live, owner edit/toggle-availability/delete from a table.
- **Search & filters**: district, category, gender preference, rent range,
  verified-owner-only.
- **Booking management**: request → pending/approved/rejected/cancelled/completed,
  with owner approve/reject actions, customer cancel, and rental
  agreement PDF download available to **both** the customer and the owner.
- **Email notifications** for every key event: booking requested, approved,
  rejected, cancelled; listing approved/declined (with remarks); owner
  verification approved/declined (with remarks); identity verification
  approved/declined; admin account creation and password resets — sent
  alongside the existing in-app notifications.
- **WhatsApp click-to-chat** button on every room listing.
- **Complaints module**: customers file reports, admin reviews/resolves/dismisses from a dedicated page.

### Known limitation: phone verification
There's no SMS gateway wired up, so phone-number-change confirmation codes
are currently emailed to the account's registered email instead of texted to
the new number. Swap `src/app/api/profile/change-phone/request/route.ts` to
call an SMS provider (e.g. Sparrow SMS, Twilio) when one is available.

### Known limitation: photo editing on existing rooms
Uploading photos works fully when creating a listing. Re-attaching new
photos to an *already-saved* room from the edit page isn't wired up yet
(needs one more nested-image API route) — flagged in the edit page itself.

## Tech stack

Next.js 15 (App Router) · TypeScript · Tailwind CSS · NextAuth (JWT) ·
Prisma ORM · PostgreSQL · jsPDF · React Email · Nodemailer

## 1. Local setup

```bash
npm install
cp .env.example .env      # fill in DATABASE_URL, NEXTAUTH_SECRET, etc.
npx prisma migrate dev --name init
npm run seed               # creates admin/owner/customer test accounts
npm run dev
```

> Already had this project running before? Pull the latest files, then run
> `npx prisma migrate dev --name sidebar-and-verification-redesign` to apply
> the schema changes (owner ID type/front/back/second-doc fields, remarks
> fields, etc). Verification data shape changed significantly this round —
> if you hit drift errors like before, `npx prisma migrate reset` is the
> fastest path on a dev database (drops data, replays migrations, reseeds).

App runs at http://localhost:3000.

Seeded logins (password `Password123` for all):
- `admin@gharsewa.com` — Admin dashboard
- `owner@gharsewa.com` — Owner dashboard (pre-verified, one sample room)
- `customer@gharsewa.com` — Customer dashboard

Generate secrets for `NEXTAUTH_SECRET` / `JWT_SECRET`:
```bash
openssl rand -base64 32
```

## 2. Environment variables

See `.env.example`. At minimum for local dev you need `DATABASE_URL`,
`NEXTAUTH_URL`, and `NEXTAUTH_SECRET`. The `SMTP_*` variables are optional
locally — without all three of `SMTP_HOST`/`SMTP_USER`/`SMTP_PASS` set,
emails (OTP codes, notifications) are printed to the server console instead
of actually sent.

## 3. Deploying

### Database — Railway (or Render/Supabase)
1. Create a new PostgreSQL instance on [Railway](https://railway.app) or
   [Render](https://render.com).
2. Copy the connection string into `DATABASE_URL`.
3. Run migrations against the production database:
   ```bash
   DATABASE_URL="<your-prod-url>" npx prisma migrate deploy
   DATABASE_URL="<your-prod-url>" npm run seed   # optional
   ```

### App — Vercel
1. Push this repository to GitHub.
2. Import the repo into [Vercel](https://vercel.com/new).
3. Add environment variables from `.env.example` in Vercel's project settings
   (`DATABASE_URL`, `NEXTAUTH_URL` = your production URL, `NEXTAUTH_SECRET`,
   `JWT_SECRET`, SMTP settings, and Cloudinary
   keys).
4. Deploy. Vercel runs `prisma generate` automatically via the `postinstall`
   script; run `prisma migrate deploy` once against the production DB (step
   above) before or after the first deploy.

### Alternative: single-host deploy (Railway/Render for both app + DB)
Both platforms can host the Next.js app directly too — set the build command
to `npm run build` and the start command to `npm run start`, with the same
environment variables.

## 4. Email (React Email + Nodemailer)

All transactional email — OTP codes, admin account creation, password
resets, listing approvals/declines, and every booking event — is built as a
**React Email** component (`src/emails/`) and sent through **Nodemailer**
over plain SMTP. Nodemailer has no native React support, so each component
is rendered to an HTML string with `@react-email/render` right before
sending. To enable real sending:

```
SMTP_HOST=""
SMTP_PORT="587"
SMTP_USER=""
SMTP_PASS=""
SMTP_FROM="GharSewa <no-reply@gharsewa.com>"
```

1. Use any SMTP provider — your own mail server, or a transactional-email
   service's SMTP credentials (Mailgun, Brevo, Amazon SES, Postmark,
   Gmail's SMTP for quick testing, etc). There's no vendor lock-in here:
   anything that speaks SMTP works.
2. **All three of `SMTP_HOST`, `SMTP_USER`, and `SMTP_PASS` must be set**
   for real sending to happen — if any one is missing, emails are logged to
   the server console instead of attempted, so a half-filled config fails
   predictably rather than throwing a cryptic auth error at send time.
3. `SMTP_PORT` 465 is treated as implicit TLS; 587 (the default) uses
   STARTTLS, which is what most providers expect.

**Quick options to actually get credentials:**
- **Gmail (fastest for testing):** enable 2-Step Verification on the
  account, then create an [App Password](https://myaccount.google.com/apppasswords).
  Use `SMTP_HOST=smtp.gmail.com`, `SMTP_PORT=587`, `SMTP_USER=<your gmail address>`,
  `SMTP_PASS=<the 16-character app password>` (not your regular Gmail password —
  that will fail with the same "Missing credentials" / auth error).
- **Mailtrap (best for local dev — catches email in a fake inbox, sends nothing real):**
  free sandbox account gives you host/port/user/pass to paste in directly.
- **Brevo, Mailgun, Postmark, SES:** each gives dedicated SMTP credentials
  in their dashboard under "SMTP settings" — same four values apply.

If you see `Nodemailer send failed: [Error: Missing credentials for "PLAIN"]`
in the server logs, it means `SMTP_HOST` is set but `SMTP_USER`/`SMTP_PASS`
are blank or wrong — double check those three values match what the
provider issued.

**Structure:**
- `src/emails/EmailLayout.tsx` — shared branded layout (logo bar, badge,
  button, footer) every template is built on top of.
- `src/emails/*.tsx` — one component per event (`AccountCreatedEmail`,
  `PasswordResetEmail`, `ListingApprovedEmail`, `ListingDeclinedEmail`,
  `BookingRequestedEmail`, `BookingApprovedEmail`, `BookingRejectedEmail`,
  `BookingCancelledEmail`, and a generic `OtpEmail` used for all OTP flows).
- `src/lib/notify.ts` — pairs each in-app notification with its matching
  email component and sends both.
- `src/lib/mailer.ts` — creates the Nodemailer transporter and renders the
  React component to HTML via `@react-email/render` before calling
  `transporter.sendMail()`.

**Previewing templates locally (optional):** these are standard React Email
components, so you can preview them in a live-reloading browser UI without
touching the app:
```bash
npm install -D react-email
npx email dev --dir src/emails
```
This isn't included in `package.json` by default to keep the required
install surface small — add it only if you want the visual preview tool.

## 5. Image uploads (now required)

Room photos and verification documents are uploaded directly from the
browser to Cloudinary via `/api/upload` (see
`src/app/api/upload/route.ts`, `src/components/FileUploadInput.tsx`, and
`src/components/MultiPhotoUpload.tsx`). You **must** set these for uploads to
work:

```
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

Get these from your Cloudinary dashboard (free tier is fine for
development). Without them, the upload endpoint returns a clear error
instead of failing silently.

## 6. Map location picker (free, no API key)

The location picker uses **OpenStreetMap + Leaflet** for the map and
**Nominatim** (OpenStreetMap's free geocoding service) for address search —
both are free and require no API key or billing setup. The Leaflet library
loads from a CDN at runtime, so nothing extra to install. Nominatim has a
light rate limit (~1 request/second) which is more than enough for normal
use; if you outgrow it, you can self-host Nominatim or switch to a paid
geocoder later by only editing `src/components/MapLocationPicker.tsx`.

## 7. Project structure

```
prisma/schema.prisma       # Full data model (users, owners, rooms, bookings, ...)
prisma/seed.ts             # Sample data + test accounts
src/app/                   # Pages (App Router) + API routes under src/app/api
src/components/            # Shared UI components
src/lib/                   # Prisma client, auth config, auth helpers, mailer
```

## 8. What you'll likely want to extend next

- Wire photo editing into the room edit page (`/dashboard/owner/rooms/[id]/edit`)
  — uploads work when creating a listing, but re-attaching new photos to an
  already-saved room needs one more API route (nested image create/delete).
- Add eSewa/Khalti online payment for deposits (listed as future scope).
- Add a review-submission form on completed bookings.
- Add pagination controls on the search page (API already supports `page`/`pageSize`).
- Wire a real SMS gateway for phone-number-change verification (see note above).
