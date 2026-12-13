**English** | [Bahasa Indonesia](README.id.md)

# Toko Mini (Midtrans Snap)

Toko Mini is a small online shop built to learn how a payment gateway works end to end with [Midtrans Snap](https://midtrans.com). A visitor browses products, fills in a checkout form, and pays in the Midtrans popup. The backend then receives Midtrans' payment notification (webhook), verifies its signature, and updates the order status automatically.

It is a learning project, not a production shop. It is useful as a reference for the full Snap flow: creating a transaction token on the server, opening the payment popup on the client, and handling the webhook safely.

## Learning goals

- Understand the flow of a payment gateway, not only how to place a pay button.
- Understand the difference between the Client Key and the Server Key.
- Handle the Midtrans notification webhook, including signature validation.
- Know how to switch from sandbox to production (`MIDTRANS_IS_PRODUCTION`).
- Practice the Next.js App Router and the NestJS module, controller, and service structure.

## Features

- Product list and product detail pages.
- Checkout form (name, email, phone number) for a single product per order.
- The backend saves the order as `pending` and requests a Snap token from Midtrans.
- Midtrans Snap payment popup on the frontend.
- Webhook handler that validates the signature (SHA-512 of order id, status code, gross amount, and server key) before updating the order.
- Order history page with the payment status: `pending`, `success`, `failed`, or `expired`.

## Payment flow

```mermaid
sequenceDiagram
    actor U as User
    participant FE as Next.js (client)
    participant BE as NestJS (server)
    participant MT as Midtrans

    U->>FE: Fill in checkout form
    FE->>BE: POST /transactions
    BE->>BE: Save order (status: pending)
    BE->>MT: Request Snap token (Server Key)
    MT-->>BE: Snap token
    BE-->>FE: Snap token
    FE->>MT: window.snap.pay(token)
    MT-->>U: Payment popup

    Note over MT,BE: After the user pays
    MT->>BE: POST /notification (webhook)
    BE->>BE: Validate signature_key
    BE->>BE: Update order status
    U->>FE: Open /orders
    FE->>BE: GET /orders
    BE-->>FE: Latest status
```

The webhook maps Midtrans statuses to order statuses: `settlement` and an accepted `capture` become `success`, `pending` stays `pending`, `deny`, `cancel`, and a non-accepted `capture` become `failed`, and `expire` becomes `expired`. Other statuses are logged and ignored.

## Tech stack

| Part | Technology |
|---|---|
| Frontend | Next.js 16 (App Router), React 19, Tailwind CSS v4 |
| Backend | NestJS 11, Prisma 7 (with the `pg` adapter), PostgreSQL |
| Validation | class-validator, class-transformer |
| Payment | Midtrans Snap (`midtrans-client`), sandbox or production |

## Project structure

```
client/                        # Next.js frontend
├── app/
│   ├── page.tsx               # product list
│   ├── product/[id]/          # product detail
│   ├── checkout/[id]/         # checkout form and Snap popup
│   ├── orders/                # order history
│   └── components/
└── lib/                       # API fetch helper and formatters
server/                        # NestJS backend
├── prisma/                    # schema, migration, seed (3 sample products)
└── src/
    ├── products/              # GET /products, GET /products/:id
    ├── transactions/          # POST /transactions (creates order and Snap token)
    ├── notifications/         # POST /notification (Midtrans webhook)
    ├── orders/                # GET /orders
    └── prisma/                # PrismaService
```

The database has two tables: `Product` (name, price, image, stock) and `Order` (buyer name, email, phone, product, total, `statusPembayaran`, and a unique `orderIdMidtrans`).

## API endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/products` | List all products |
| GET | `/products/:id` | Product detail |
| POST | `/transactions` | Save an order as `pending` and return a Snap token. Body: `produkId`, `namaPembeli`, `email`, `noHp` |
| POST | `/notification` | Midtrans webhook, updates the order status |
| GET | `/orders` | Order history, newest first, with the product |

## Getting started

Prerequisites: Node.js 20 or newer, a running PostgreSQL database, and a [Midtrans Sandbox](https://dashboard.midtrans.com) account for the Server Key and Client Key (Settings, Access Keys).

**Backend**

```bash
cd server
npm install
cp .env.example .env     # fill in DATABASE_URL, PORT, and the MIDTRANS_* values
npx prisma migrate dev
npx prisma db seed
npm run start:dev        # http://localhost:2000 by default
```

**Frontend**

```bash
cd client
npm install
# create .env.local with the variables below
npm run dev              # http://localhost:3000
```

Environment variables (names only):

| File | Variable | Purpose |
|---|---|---|
| `server/.env` | `DATABASE_URL` | PostgreSQL connection string |
| `server/.env` | `PORT` | Backend port (defaults to 2000 when empty) |
| `server/.env` | `MIDTRANS_SERVER_KEY` | Secret key, never expose it to the frontend |
| `server/.env` | `MIDTRANS_CLIENT_KEY` | Client key from the Midtrans dashboard |
| `server/.env` | `MIDTRANS_IS_PRODUCTION` | `false` for sandbox |
| `client/.env.local` | `NEXT_PUBLIC_API_URL` | Backend URL, for example `http://localhost:2000` |
| `client/.env.local` | `NEXT_PUBLIC_MIDTRANS_CLIENT_KEY` | Safe to use in the browser |
| `client/.env.local` | `NEXT_PUBLIC_MIDTRANS_IS_PRODUCTION` | `false` for sandbox |

Tests: `npm run test` and `npm run test:e2e` in `server/`.

### Testing the webhook locally

Midtrans servers cannot reach `localhost`. To test the real webhook from the sandbox, expose the backend with a tunnel such as [ngrok](https://ngrok.com):

```bash
ngrok http 2000
```

Then register `https://<your-tunnel>/notification` as the Payment Notification URL in the Midtrans dashboard (Settings, Configuration).

## Context

Personal learning project about integrating a payment gateway. The interface uses a minimal monochrome theme where color appears only on payment status indicators.
