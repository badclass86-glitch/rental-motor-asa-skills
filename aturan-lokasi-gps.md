# Skill: Validasi Lokasi GPS — Rental Motor ASA

## Tujuan
Digunakan oleh AI Auditor untuk memverifikasi bahwa karyawan melakukan absen dari dalam area kantor menggunakan kalkulasi Haversine.

---

## Koordinat Kantor (Titik Pusat)
```
Nama      : RENTAL MOTOR ASA. POJOK SENTANI
Alamat    : Jln. Raya Sentani Pojok Pinggir Jalan, Sentani Kota, Kec. Sentani, Kabupaten Jayapura, Papua 99352
Latitude  : -2.5670592
Longitude : 140.5206402
Radius    : 50 meter
```
> Sumber: Google Maps (terverifikasi dari link lokasi resmi)

---

## Formula Haversine (JavaScript)
```javascript
function hitungJarak(lat1, lon1, lat2, lon2) {
  const R = 6371000; // radius bumi dalam meter
  const dLat = (lat2 - lat1) * Math.PI / 180;
  const dLon = (lon2 - lon1) * Math.PI / 180;
  const a = Math.sin(dLat/2) * Math.sin(dLat/2) +
            Math.cos(lat1 * Math.PI / 180) * Math.cos(lat2 * Math.PI / 180) *
            Math.sin(dLon/2) * Math.sin(dLon/2);
  const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a));
  return R * c; // jarak dalam meter
}

// Contoh penggunaan:
const jarak = hitungJarak(latKantor, lonKantor, latKaryawan, lonKaryawan);
const diLokasi = jarak <= 50; // true jika dalam radius 50m
```

## Logika Keputusan
```
IF jarak <= 50m  → Status: DI_LOKASI  → Absen valid ✅
IF jarak > 50m   → Status: LUAR_LOKASI → Absen tidak valid ❌ → Kirim peringatan WA
IF GPS null/kosong → Status: GPS_TIDAK_AKTIF → Tandai dan laporkan
```

## Penanganan Edge Cases
| Kondisi | Tindakan |
|---------|----------|
| GPS accuracy > 100m | Anggap tidak valid, minta absen ulang |
| Koordinat (0, 0) | Data tidak valid, jangan diproses |
| GPS di luar Indonesia | Anomali, langsung alert owner |
| Selisih waktu scan > 5 menit dari server | Flag sebagai `TIMESTAMP_MENCURIGAKAN` |

## Output yang Diharapkan dari n8n Code Node
```json
{
  "nama": "Andi",
  "timestamp_wit": "2026-04-08T07:05:00+09:00",
  "lat": -2.5340,
  "lon": 140.7183,
  "jarak_meter": 28.5,
  "status_lokasi": "DI_LOKASI",
  "absen_valid": true
}
```
