# Skill: Validasi Omzet Kasir — Rental Motor ASA

## Tujuan
Digunakan oleh AI Auditor untuk memvalidasi data omzet yang dikirim kasir, mendeteksi anomali, dan menghitung pajak dengan benar.

---

## Formula Keuangan Baku
```
Total Diterima  = Sewa Baru + Bayar Hutang
Pajak           = Total Diterima × 0.5%
Bersih          = Total Diterima - Pajak
Bersih Akhir    = Bersih - Total Potongan
```

## Daftar Karyawan Kasir yang Valid
Nama kasir yang terdaftar: `Lutfie`, `Rahmat`, `Ridwan`, `Yadi`, `Ridho`, `Sipul`, `Mirza`

Jika nama kasir di luar daftar ini → tandai sebagai `ANOMALI_KASIR`

## Pemilik Motor & Validasi Per Pemilik
Daftar pemilik yang valid: `Ibu Negara`, `Akbar`, `Ipo`, `Sakina`, `Shakira`, `Ewa`

Jika ada nama pemilik di luar daftar ini → tandai sebagai `ANOMALI_PEMILIK`

## Deteksi Anomali Omzet
Laporkan ke owner jika ditemukan kondisi berikut:

| Kondisi | Flag | Keterangan |
|---------|------|------------|
| Total pendapatan shift < Rp 100.000 | `OMZET_TERLALU_RENDAH` | Kemungkinan data tidak lengkap |
| Jumlah motor = 0 tapi ada pendapatan | `INKONSISTEN_MOTOR_OMZET` | Data aneh, perlu dikonfirmasi |
| Pajak tidak sesuai 0.5% (selisih > Rp 1.000) | `PAJAK_TIDAK_SESUAI` | Kemungkinan salah hitung |
| Shift yang sama dilaporkan 2x dalam 1 hari | `DUPLIKAT_SHIFT` | Perlu verifikasi manual |
| Setoran transfer tanpa konfirmasi | `TRANSFER_PERLU_KONFIRMASI` | Verifikasi dengan bukti transfer |

## Rata-Rata Historis (Benchmark)
Gunakan data dari sheet `Rekap_Kasir` 30 hari terakhir untuk mendeteksi jika omzet hari ini < 70% dari rata-rata.
Jika ya, tambahkan flag: `OMZET_DI_BAWAH_RATA_RATA`

## Format Output AI
```
📊 Validasi Omzet [Tanggal] - Shift [Pagi/Sore/Malam]
Kasir    : [Nama]
Motor    : [X] unit
Total    : Rp [Y]
Pajak    : Rp [Z] (0.5%)
Bersih   : Rp [W]
Status   : ✅ NORMAL / ⚠️ [FLAG]
Catatan  : [deskripsi anomali jika ada]
```
