# ExpressGit — Shipment Tracking & Logistics Platform

A full-stack parcel tracking and logistics operations platform with a public tracking experience, customer accounts, and an administrator console for managing shipments, locations, support conversations, and notifications.

## Features

- **Public tracking** — customers look up shipments by tracking number and view status, route, location history, and estimated delivery.
- **Customer accounts** — registration, sign-in, and a personal account view of shipments and delivery updates.
- **Administrator console** — create, edit, and delete shipments; update status and live location; manage proof of delivery; search and filter inventory.
- **Support inbox** — threaded customer conversations tied to tracking numbers with admin replies.
- **Email notifications** — status and location updates sent to customers when a receiver address is present.
- **Interactive map** — route and current location visualization using Google Maps.
- **User management** — view and remove registered users.

## Technology Stack

- **Frontend**: React 19, Vite, TypeScript, Tailwind CSS, Radix UI, React Router
- **Backend**: Node.js API handlers (compatible with serverless deployment), Supabase for persistence and authentication
- **Email**: Nodemailer over SMTP
- **Maps**: Google Maps JavaScript API
- **Deployment**: Vercel static build and API functions, or a standalone Node server

## Architecture

```
expressgit/
├── src/                 # React application (pages, components, hooks, styles)
├── lib/api/             # API handlers: auth, shipments, tracking, support, admin
├── api/                 # Serverless entry point
├── server.js            # Standalone Node API server
├── local-dev-server.js  # Local frontend + API development server
├── public/              # Static public assets
├── scripts/             # Smoke tests and data seeding
├── deploy/              # Reverse proxy and systemd examples
└── supabase-schema.sql  # Database schema
```

## Getting Started

### Prerequisites

- Node.js 20+
- A Supabase project for the database and authentication
- SMTP credentials for notification email
- Google Maps API key for map rendering

### Local Development

```bash
npm install
npm run dev       # Vite frontend
npm run dev:api   # Local API server
```

Configure the Supabase URL and keys, admin credentials, SMTP settings, mail sender address, and Google Maps key for your environment. Initialize the database with `supabase-schema.sql`.

### Production Build

```bash
npm run build
npm start
```

## Admin Console

The administrator console is available at `/admin-login`. It provides a dashboard with shipment metrics, a searchable shipment inventory, quick creation presets, a full shipment editor, live location updates, a support inbox, user management, and notification status feedback. See `ADMIN_GUIDE.md` for the complete walkthrough.

## Security Notes

- Store Supabase service keys, SMTP credentials, and admin secrets only in deployment environment settings.
- Enforce HTTPS and secure cookie flags in production.
- Restrict admin routes to authenticated administrators and review Row Level Security policies before launch.
- Never commit local environment files or tokens.

## Testing

```bash
npm run test:smoke
```
