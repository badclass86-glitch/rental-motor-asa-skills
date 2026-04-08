# Rental Motor ASA — AI Auditor Skills

Kumpulan skill files untuk **n8n AI Auditor** sistem kasir Rental Motor ASA.

Skill files ini dibaca oleh AI Agent di n8n untuk memandu cara mengaudit data kasir dan absensi karyawan secara otomatis.

---

## Daftar Skill

| File | Fungsi |
|------|--------|
| `aturan-absensi.md` | Aturan jam masuk, toleransi, dan perhitungan denda keterlambatan |
| `validasi-omzet.md` | Validasi data omzet kasir, deteksi anomali, verifikasi pajak 0.5% |
| `format-laporan-wa.md` | Template pesan WhatsApp laporan shift ke owner |
| `aturan-lokasi-gps.md` | Validasi lokasi absen via Haversine GPS (radius 50m) |

---

## Cara Kerja

```
n8n AI Agent
    ↓
[Tool: List Files]  → Lihat skill apa yang tersedia di repo ini
    ↓
[Tool: Get File]    → Ambil skill yang relevan dengan task saat ini
    ↓
[AI: Claude]        → Gunakan isi skill sebagai panduan audit
    ↓
[Output]            → Update Google Sheets + Kirim WA ke owner
```

---

## Update Skill

Untuk mengubah aturan bisnis (misal: ubah denda, ubah jam masuk, ubah koordinat kantor):
1. Edit file `.md` yang sesuai langsung di GitHub
2. Tidak perlu ubah workflow n8n sama sekali
3. Perubahan langsung berlaku di audit berikutnya

---

**Owner:** Muhammad Akbar — Rental Motor ASA, Jayapura Papua
**Sistem:** n8n Cloud + Google Sheets + Fonnte WhatsApp + Claude AI
