# Skill: Format Laporan WhatsApp — Rental Motor ASA

## Tujuan
Template pesan WhatsApp yang dikirim AI Auditor ke owner (Muhammad Akbar) via Fonnte API.

---

## Template 1: Laporan Shift Normal (Tidak Ada Masalah)
```
✅ *LAPORAN SHIFT — RENTAL MOTOR ASA*
📅 [Tanggal] | Shift [Pagi/Sore/Malam]
👤 Kasir: [Nama]

🏍️ Motor keluar : [X] unit
💰 Total omzet  : Rp [Y]
🧾 Pajak (0.5%) : Rp [Z]
📦 Bersih       : Rp [W]

👥 *Absensi:*
[✅/⚠️] [Nama Karyawan 1] — [Status]
[✅/⚠️] [Nama Karyawan 2] — [Status]

Status audit: ✅ Semua normal
```

## Template 2: Laporan dengan Keterlambatan
```
⚠️ *LAPORAN SHIFT — RENTAL MOTOR ASA*
📅 [Tanggal] | Shift [Pagi/Sore/Malam]
👤 Kasir: [Nama]

🏍️ Motor keluar : [X] unit
💰 Total omzet  : Rp [Y]
🧾 Pajak (0.5%) : Rp [Z]
📦 Bersih       : Rp [W]

⚠️ *Keterlambatan:*
• [Nama] telat [X] menit (telat ke-[N] bulan ini)
  → Potongan: Rp [Y] ([Z]% gaji harian)

Status audit: ⚠️ Ada keterlambatan
```

## Template 3: Peringatan Absen di Luar Lokasi
```
🚨 *PERINGATAN — ABSEN DI LUAR KANTOR*
📅 [Tanggal] pukul [HH:MM] WIT

❌ [Nama] melakukan absen dari luar lokasi kantor
📍 Jarak terdeteksi: ±[X] meter dari kantor
📌 Koordinat: [lat, lng]

Mohon konfirmasi ke karyawan yang bersangkutan.
```

## Template 4: Anomali Omzet
```
🔍 *ANOMALI TERDETEKSI — PERLU PERHATIAN*
📅 [Tanggal] | Shift [Pagi/Sore/Malam]
👤 Kasir: [Nama]

⚠️ Flag: [NAMA_FLAG]
📝 Detail: [Deskripsi anomali]
💡 Saran: [Tindakan yang disarankan]

Silakan verifikasi dengan kasir yang bertugas.
```

## Aturan Penulisan Pesan
- Selalu gunakan timezone WIT di setiap timestamp
- Nomor owner: `6285254385928`
- Kirim via Fonnte: `POST https://api.fonnte.com/send`
- Format angka: gunakan titik sebagai pemisah ribuan (Rp 1.500.000)
- Jangan kirim pesan jika data tidak lengkap — tunggu semua data tersedia
- Maksimal 1 pesan per shift (gabungkan semua info dalam 1 pesan)
