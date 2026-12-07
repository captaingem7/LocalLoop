# LocalLoop
https://6b16a00b911881271095e9ce--ocalloop.netlify.app/
LocalLoop connects travellers with local guides and self-guided journeys across India. Browse 25 destinations, pick a local guide or a ready-made package, and book with an online advance.

<!-- Add your live link here, e.g. **Live demo:** https://your-site.netlify.app -->

<!-- Add 2-3 screenshots here, e.g. ![Home page](docs/home.png) -->

## Features

- **India Atlas:** 25 destinations with region filters and dedicated place pages
- **Photos and motion:** 6-image galleries per place (Wikimedia Commons) and short looping video clips for selected destinations (Kochi/Athirappilly, Goa, Varanasi, Hampi, Rishikesh). The clips are real footage, not live webcams.
- **Local guides:** browse by city and language, register as a guide, leave reviews after completed tours
- **Packages:** 18 self-guided journeys across India
- **Bookings and payments:** Razorpay checkout with server-side signature verification
- **Booking lookup:** check a booking with its booking code (`LL-...`)

## Payment model

| Booking type | Paid online | Paid later |
| --- | --- | --- |
| Local guide | 10% advance | Remaining balance paid directly to the guide on tour |
| Guidance package | 100% of the total | Nothing |

## Tech stack

- React 18 + Vite, with `motion` and Three.js (`@react-three/fiber`) for visuals
- Netlify Functions for the production API, with data stored in Netlify Blobs
- Node.js + Express + SQLite (`better-sqlite3`) for the optional local server
- Razorpay for payments

## Run it locally

You need [Node.js](https://nodejs.org) (LTS version).

```bash
npm install
npm run dev
```

- App: http://localhost:5173
- API health check: http://localhost:4000/api/health

The local server creates its SQLite database automatically at `server/localloop.db`. This file is ignored by Git.

## Environment variables

Copy `.env.example` to `.env` for local use. On Netlify, add them under **Project configuration → Environment variables**.

| Variable | Needed for | Notes |
| --- | --- | --- |
| `RAZORPAY_KEY_ID` | Real payments | From the Razorpay dashboard. Start with test keys. |
| `RAZORPAY_KEY_SECRET` | Real payments | Keep it secret. Never put it in React code or commit it. |
| `ADMIN_TOKEN` | Admin routes | Any long random string. Sent in the `x-admin-token` header. |
| `ALLOW_DEMO_PAYMENTS` | Testing | Set to `true` to let bookings be marked paid without Razorpay. Remove it before going live. |
| `ALLOWED_ORIGIN` | Optional | Restricts browser access to one site address. Defaults to your Netlify site URL. |

Without Razorpay keys and without `ALLOW_DEMO_PAYMENTS=true`, the payment step returns an error on purpose, so nobody can get a free booking.

## Deploy on Netlify

1. Push the repo to GitHub and import it in Netlify.
2. Use these settings (they are already in `netlify.toml`):
   - Branch: `main`
   - Build command: `npm run build`
   - Publish directory: `dist`
   - Functions directory: `netlify/functions`
3. Add the environment variables above and redeploy.
4. Test with Razorpay **test mode** before using live keys.

## API overview

Public routes:

```
GET    /api/health
GET    /api/guides
GET    /api/guides/:id
POST   /api/guides
GET    /api/packages
POST   /api/bookings
GET    /api/bookings/:bookingCode
POST   /api/payments/create-order
POST   /api/payments/verify
POST   /api/reviews
```

Admin routes (need the `x-admin-token` header):

```
GET    /api/admin/stats
GET    /api/admin/guides               guides waiting for approval
PATCH  /api/admin/guides/:id           body: { "action": "approve" | "reject" }
PATCH  /api/bookings/:bookingCode      body: { "status": "CONFIRMED" | "COMPLETED" | "CANCELLED" }
```

### Approving new guides

New guide sign-ups are hidden until you approve them. Open `https://your-site.netlify.app/#admin`, enter your `ADMIN_TOKEN`, and approve or reject each profile.

Example:

```bash
curl -H "x-admin-token: YOUR_TOKEN" https://your-site.netlify.app/api/admin/stats
```

## Project structure

```
src/                     React app (main.jsx, styles.css)
netlify/functions/api.js Production API (Netlify Functions + Blobs)
server/index.js          Optional local Express + SQLite server
netlify.toml             Netlify build and redirect settings
```

## Image credits

Destination photos come from Wikimedia Commons, and each place page links to its source. Licenses and credits differ per image, so check the source page before any commercial use.

## Roadmap

- Guide login and identity verification
- Email or SMS booking confirmations
- Maps and meeting points
- Move data from Netlify Blobs to a real database
- Automated tests

## Status

This is an MVP. Add real authentication, guide verification and a full test pass before a public launch.

## License

MIT. See [LICENSE](LICENSE).
