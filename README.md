# Kirim email transaksional dari Laravel — contoh f14.dev

Contoh minimal mengirim email transaksional (OTP, invoice, reset
password, notifikasi pesanan) dari aplikasi Laravel memakai
[f14.dev](https://f14.dev/email-transaksional-indonesia), layanan email
transaksional Indonesia dengan harga Rupiah dan pembayaran QRIS.

Panduan lengkap: [f14.dev/docs](https://f14.dev/docs)

## Persiapan

1. Buat akun di [f14.dev](https://f14.dev) — paket Free 3.000 email/bulan.
2. Verifikasi domain pengirim dan buat API key di dashboard.
3. Tambahkan ke `.env`:

```bash
F14_API_KEY=...
```

4. Daftarkan di `config/services.php`:

```php
'f14' => [
    'key' => env('F14_API_KEY'),
],
```

## Kirim email

```php
<?php

use Illuminate\Support\Facades\Http;

function kirimEmail(string $to, string $subject, string $html): bool
{
    $response = Http::withToken(config('services.f14.key'))
        ->acceptJson()
        ->post('https://app.f14.dev/api/v1/emails', [
            'from' => 'Toko Kamu <no-reply@domainkamu.id>',
            'to' => [$to],
            'subject' => $subject,
            'html' => $html,
        ]);

    return $response->successful();
}

// Contoh OTP
$code = str_pad((string) random_int(0, 999999), 6, '0', STR_PAD_LEFT);
// Simpan hash $code di cache/database dengan masa berlaku 5 menit,
// lalu kirim:
kirimEmail(
    $user->email,
    "{$code} adalah kode verifikasi kamu",
    "<p>Kode verifikasi kamu: <strong>{$code}</strong></p>"
    . "<p>Berlaku 5 menit. Jangan bagikan kode ini ke siapa pun.</p>"
);
```

> Sesuaikan format payload dengan dokumentasi resmi di
> [f14.dev/docs](https://f14.dev/docs) sebelum dipakai di production.
> Untuk pengiriman massal atau lambat, jalankan lewat queue job Laravel
> supaya request pengguna tidak menunggu.

## Catatan

- Kode OTP dibuat dan diverifikasi di aplikasi kamu; f14.dev hanya
  mengantar emailnya.
- API key hanya di server, tidak pernah di kode sisi klien.
- Overwatch, firewall email f14.dev, memblokir alamat sekali pakai dan
  daftar blokir sebelum kirim sehingga kuota tidak terbuang ke alamat palsu.

## Harga

Free 3.000 email/bulan. Developer Rp99.000/bulan untuk 50.000 email
(Rp1,98/email). Top-up Rp2/email mulai Rp200.000, kuota tidak
kedaluwarsa. Detail di [f14.dev/pricing](https://f14.dev/pricing).
