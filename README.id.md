[English](README.md) | **Bahasa Indonesia**

# Toko Mini (Midtrans Snap)

Toko Mini adalah toko online kecil yang dibuat untuk mempelajari cara kerja payment gateway dari awal sampai akhir dengan [Midtrans Snap](https://midtrans.com). Pengunjung melihat produk, mengisi formulir checkout, lalu membayar di popup Midtrans. Backend kemudian menerima notifikasi pembayaran (webhook) dari Midtrans, memverifikasi signature-nya, dan memperbarui status pesanan secara otomatis.

Ini adalah proyek belajar, bukan toko untuk produksi. Proyek ini berguna sebagai acuan alur Snap secara utuh: membuat token transaksi di server, membuka popup pembayaran di klien, dan menangani webhook dengan aman.

## Tujuan belajar

- Memahami alur kerja payment gateway, bukan sekadar memasang tombol bayar.
- Memahami perbedaan Client Key dan Server Key.
- Menangani webhook notifikasi Midtrans, termasuk validasi signature.
- Mengetahui cara beralih dari sandbox ke produksi (`MIDTRANS_IS_PRODUCTION`).
- Berlatih dengan Next.js App Router serta struktur module, controller, dan service di NestJS.

## Fitur

- Halaman daftar produk dan detail produk.
- Formulir checkout (nama, email, nomor HP) untuk satu produk per pesanan.
- Backend menyimpan pesanan sebagai `pending` dan meminta Snap token dari Midtrans.
- Popup pembayaran Midtrans Snap di frontend.
- Handler webhook yang memvalidasi signature (SHA-512 dari order id, status code, gross amount, dan server key) sebelum memperbarui pesanan.
- Halaman riwayat pesanan dengan status pembayaran: `pending`, `success`, `failed`, atau `expired`.

## Alur pembayaran

```mermaid
sequenceDiagram
    actor U as Pengguna
    participant FE as Next.js (klien)
    participant BE as NestJS (server)
    participant MT as Midtrans

    U->>FE: Isi formulir checkout
    FE->>BE: POST /transactions
    BE->>BE: Simpan pesanan (status: pending)
    BE->>MT: Minta Snap token (Server Key)
    MT-->>BE: Snap token
    BE-->>FE: Snap token
    FE->>MT: window.snap.pay(token)
    MT-->>U: Popup pembayaran

    Note over MT,BE: Setelah pengguna membayar
    MT->>BE: POST /notification (webhook)
    BE->>BE: Validasi signature_key
    BE->>BE: Perbarui status pesanan
    U->>FE: Buka /orders
    FE->>BE: GET /orders
    BE-->>FE: Status terbaru
```

Webhook memetakan status Midtrans ke status pesanan: `settlement` dan `capture` yang diterima menjadi `success`, `pending` tetap `pending`, `deny`, `cancel`, dan `capture` yang tidak diterima menjadi `failed`, serta `expire` menjadi `expired`. Status lain dicatat di log dan diabaikan.

## Teknologi

| Bagian | Teknologi |
|---|---|
| Frontend | Next.js 16 (App Router), React 19, Tailwind CSS v4 |
| Backend | NestJS 11, Prisma 7 (dengan adapter `pg`), PostgreSQL |
| Validasi | class-validator, class-transformer |
| Pembayaran | Midtrans Snap (`midtrans-client`), sandbox atau produksi |

## Struktur proyek

```
client/                        # frontend Next.js
├── app/
│   ├── page.tsx               # daftar produk
│   ├── product/[id]/          # detail produk
│   ├── checkout/[id]/         # formulir checkout dan popup Snap
│   ├── orders/                # riwayat pesanan
│   └── components/
└── lib/                       # helper fetch API dan format
server/                        # backend NestJS
├── prisma/                    # skema, migrasi, seed (3 produk contoh)
└── src/
    ├── products/              # GET /products, GET /products/:id
    ├── transactions/          # POST /transactions (membuat pesanan dan Snap token)
    ├── notifications/         # POST /notification (webhook Midtrans)
    ├── orders/                # GET /orders
    └── prisma/                # PrismaService
```

Basis data memiliki dua tabel: `Product` (nama, harga, gambar, stok) dan `Order` (nama pembeli, email, nomor HP, produk, total, `statusPembayaran`, dan `orderIdMidtrans` yang unik).

## Endpoint API

| Method | Endpoint | Keterangan |
|---|---|---|
| GET | `/products` | Daftar semua produk |
| GET | `/products/:id` | Detail produk |
| POST | `/transactions` | Menyimpan pesanan sebagai `pending` dan mengembalikan Snap token. Body: `produkId`, `namaPembeli`, `email`, `noHp` |
| POST | `/notification` | Webhook Midtrans, memperbarui status pesanan |
| GET | `/orders` | Riwayat pesanan, terbaru lebih dulu, beserta produknya |

## Memulai

Prasyarat: Node.js 20 atau lebih baru, basis data PostgreSQL yang berjalan, dan akun [Midtrans Sandbox](https://dashboard.midtrans.com) untuk mengambil Server Key dan Client Key (Settings, Access Keys).

**Backend**

```bash
cd server
npm install
cp .env.example .env     # isi DATABASE_URL, PORT, dan nilai MIDTRANS_*
npx prisma migrate dev
npx prisma db seed
npm run start:dev        # bawaan http://localhost:2000
```

**Frontend**

```bash
cd client
npm install
# buat .env.local dengan variabel di bawah
npm run dev              # http://localhost:3000
```

Variabel lingkungan (hanya nama):

| Berkas | Variabel | Kegunaan |
|---|---|---|
| `server/.env` | `DATABASE_URL` | Connection string PostgreSQL |
| `server/.env` | `PORT` | Port backend (bawaan 2000 jika kosong) |
| `server/.env` | `MIDTRANS_SERVER_KEY` | Kunci rahasia, jangan diekspos ke frontend |
| `server/.env` | `MIDTRANS_CLIENT_KEY` | Client key dari dasbor Midtrans |
| `server/.env` | `MIDTRANS_IS_PRODUCTION` | `false` untuk sandbox |
| `client/.env.local` | `NEXT_PUBLIC_API_URL` | URL backend, misalnya `http://localhost:2000` |
| `client/.env.local` | `NEXT_PUBLIC_MIDTRANS_CLIENT_KEY` | Aman dipakai di peramban |
| `client/.env.local` | `NEXT_PUBLIC_MIDTRANS_IS_PRODUCTION` | `false` untuk sandbox |

Pengujian: `npm run test` dan `npm run test:e2e` di folder `server/`.

### Menguji webhook secara lokal

Server Midtrans tidak dapat mengakses `localhost`. Untuk menguji webhook asli dari sandbox, buka akses backend dengan tunnel seperti [ngrok](https://ngrok.com):

```bash
ngrok http 2000
```

Lalu daftarkan `https://<tunnel-anda>/notification` sebagai Payment Notification URL di dasbor Midtrans (Settings, Configuration).

## Konteks

Proyek belajar pribadi tentang integrasi payment gateway. Antarmukanya memakai tema monokrom minimalis, dengan warna hanya muncul pada indikator status pembayaran.
