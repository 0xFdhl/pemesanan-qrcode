# Sistem Order QR Code Café

Sistem pemesanan makanan berbasis QR Code untuk cafe

## Fitur Utama

- Order via QR Code per meja
- Identitas meja otomatis (customer tidak perlu input nomor meja)
- Real-time notification ke kasir & customer
- Status order yang bisa dilacak customer
- Order harus dikonfirmasi kasir dulu (anti iseng)
- Bisa dijalankan di cloud (tidak harus satu jaringan)

## Tech Stack (Rekomendasi)

**Backend:**
- Node.js (Express / NestJS)
- Socket.io (real-time)
- Database: PostgreSQL atau MongoDB

**Frontend:**
- Next.js (React) + Tailwind
- Socket.io client

**Hosting:**
- Frontend: Vercel
- Backend: Railway / Render / VPS

## Cara Kerja (Logic Utama)

### 1. Setup Meja & QR Code

Setiap meja memiliki QR Code unik.

Contoh:
- Meja 1 → `https://cafe.com/order/meja-1`
- Meja 5 → `https://cafe.com/order/meja-5`

Versi lebih aman (pakai token):
- Meja 5 → `https://cafe.com/order/x7k9p2m`

Di database:

| id | nomor_meja | token     | status |
|----|------------|-----------|--------|
| 5  | 5          | x7k9p2m   | aktif  |

### 2. Alur Customer Memesan

1. Customer duduk di meja tertentu (contoh: Meja 5)
2. Scan QR Code yang ada di meja tersebut
3. Sistem langsung mengetahui bahwa order berasal dari Meja 5
4. Customer memilih menu dan menekan "Pesan"
5. Data dikirim ke backend beserta identitas meja

Contoh data yang dikirim:

```json
{
  "tableToken": "x7k9p2m",
  "items": [
    { "name": "Nasi Goreng", "qty": 1 },
    { "name": "Es Teh", "qty": 2 }
  ],
  "note": "Pedas sedikit"
}
```

### 3. Logic Backend

1. Terima data order
2. Cek token → dapatkan nomor meja
3. Validasi token & meja masih aktif
4. Simpan order dengan status awal: `Menunggu Konfirmasi`
5. Kirim notifikasi real-time ke kasir via Socket.io

### 4. Sisi Kasir / Pelayan

Dashboard kasir menampilkan:

- Notifikasi order baru + bunyi
- Nomor meja asal order
- Detail item pesanan
- Tombol **Terima** / **Tolak**
- Update status order (Sedang Dimasak → Siap Diantar → Selesai)

Contoh tampilan order:

> **Order Baru - Meja 5**  
> - Nasi Goreng x1  
> - Es Teh x2  
> Catatan: Pedas sedikit  
> Status: Menunggu Konfirmasi

### 5. Status Order (Real-time)

| Status di Kasir           | Yang Dilihat Customer                     |
|---------------------------|-------------------------------------------|
| Menunggu Konfirmasi       | Pesanan menunggu konfirmasi kasir         |
| Diterima / Sedang Dimasak | Pesanan sedang disiapkan                  |
| Siap Diantar              | Pesanan siap, sebentar lagi diantar       |
| Selesai                   | Selamat menikmati                         |
| Ditolak                   | Maaf, pesanan tidak dapat diproses        |

Customer melihat perubahan status secara real-time tanpa perlu refresh (menggunakan Socket.io).

## Sistem Notifikasi

### Notifikasi ke Kasir
- Order baru masuk
- Bunyi notifikasi
- Badge / pop-up di dashboard
- Browser notification (opsional)

### Notifikasi ke Customer
- Order diterima
- Sedang dimasak
- Siap diantar
- Selesai / Ditolak

Semua notifikasi real-time menggunakan **Socket.io**.

## Keamanan (Anti Iseng)

Karena sistem berjalan di cloud, ada risiko orang luar memesan tanpa berada di café. Berikut pengamannya:

1. **Order harus dikonfirmasi kasir** terlebih dahulu (paling penting)
2. QR Code menggunakan **token acak**, bukan nomor meja polos
3. Token bisa dibuat expired / diganti berkala
4. Opsional: customer harus memasukkan kode pendek yang tertera di meja
5. Rate limiting untuk mencegah spam order

## Alur Singkat Keseluruhan

1. QR di meja sudah mengandung identitas meja
2. Customer scan QR → sistem tahu meja berapa
3. Customer pesan → data meja ikut terkirim
4. Backend simpan order + kirim notifikasi ke kasir
5. Kasir terima/tolak + update status
6. Customer menerima update status secara real-time

## Struktur Database Sederhana (Contoh)

**tables**
- id
- nomor_meja
- token
- status (aktif/nonaktif)

**orders**
- id
- table_id
- status
- note
- created_at

**order_items**
- id
- order_id
- menu_id
- qty
- harga

**menus**
- id
- nama
- harga
- kategori
- tersedia
