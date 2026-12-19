# Lines By AMS

A bilingual (English / Arabic) fashion talent marketplace for Qatar. Agencies list
fashion talent, customers browse and hire them, boutiques sell products, and an
admin approves agencies and manages the platform. Prices are in QAR.

## Features

- **Talent marketplace:** browse and filter talent, view profiles and portfolios, send hire requests and track them.
- **Shops and products:** boutique pages, product details, and a shop owner dashboard for editing products.
- **Roles:** customer, agency (approved by an admin before listing talent), and admin.
- **Messaging:** conversations between customers and agencies for each hire.
- **Payments:** Stripe for hire payments, with a webhook endpoint.
- **Support chat:** an assistant that answers questions about the platform from a built-in knowledge base.
- **Bilingual UI:** English and Arabic with right-to-left layout (`react-i18next`).
- **Security basics:** Helmet headers, rate limiting, input sanitising, JWT auth, and a server that refuses to start in production without a strong `JWT_SECRET` and a database URL.

## Tech stack

| Part | Stack |
|---|---|
| `client/` | React 19, Vite, React Router, i18next, Stripe.js |
| `admin/` | React, Vite (separate admin panel) |
| `server/` | Node.js, Express 5, MongoDB with Mongoose, JWT, Stripe, Cloudinary, Nodemailer |

## Run it locally

You need Node.js 20 or newer.

```bash
# API: with no MONGO_URI set it starts an in-memory MongoDB and seeds sample data
cd server
npm install
npm run dev              # http://localhost:5000/api

# Storefront
cd ../client
cp .env.example .env     # points the app at http://localhost:5000/api
npm install
npm run dev              # http://localhost:5173

# Admin panel
cd ../admin
npm install
npm run dev              # http://localhost:5174
```

To create an admin account, set `ADMIN_EMAIL` and `ADMIN_PASS` (and optionally `ADMIN_NAME`) and run `npm run seed:admin` in `server/`. Always set your own password: the script has a built-in default for local use.

The storefront can also run with no backend: build it with `VITE_DEMO=true` (this is how the GitHub Pages showcase is built).

## Configuration

Copy `server/.env.example` to `server/.env`. The main settings are `MONGO_URI`,
`JWT_SECRET`, `CLIENT_URL`, the Stripe keys, the Cloudinary keys for image
uploads and the SMTP settings for owner notifications. Never commit `.env`
files; they are already in `.gitignore`.

## Deployment

- **API:** `render.yaml` describes a Render web service for `server/` (Railway is also configured in `server/railway.json`).
- **Frontends:** `client/` and `admin/` each include Netlify and Vercel config.
- **Showcase:** `.github/workflows/pages.yml` builds a demo of the storefront for GitHub Pages.

## Project layout

```
client/   customer and agency storefront
admin/    admin panel
server/   Express API (routes, controllers, models, middleware)
```
