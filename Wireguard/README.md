# 🛡️ Ringkasan WireGuard MikroTik

Dokumen ini berisi ringkasan konfigurasi client WireGuard untuk koneksi ke server MikroTik.

## 📂 File Utama

- `catatan.ipynb` → dokumentasi utama versi notebook
- `wg.conf` → template konfigurasi client WireGuard

## ⚙️ Ringkasan Konfigurasi `wg.conf`

### 👤 `[Interface]` (Sisi Client)

- `PrivateKey` : kunci privat client (harus rahasia)
- `Address` : IP tunnel client (contoh: `10.8.0.2/24`)
- `DNS` : DNS opsional (contoh: `8.8.8.8, 1.1.1.1`)

### 🌐 `[Peer]` (Sisi Server MikroTik)

- `PublicKey` : public key server MikroTik
- `PresharedKey` : opsional, aktifkan jika PSK dipakai di kedua sisi
- `Endpoint` : IP/domain server dan port WireGuard
- `AllowedIPs` : subnet yang diarahkan lewat tunnel
- `PersistentKeepalive = 25` : membantu kestabilan koneksi di balik NAT

## 🚀 Langkah Cepat

1. Isi semua placeholder `GANTI_DENGAN_...` di `wg.conf`.
2. Import/masukkan konfigurasi ke aplikasi WireGuard client.
3. Aktifkan tunnel dan uji koneksi ke subnet `10.8.0.0/24`.

## 🔐 Catatan Keamanan

- Jangan pernah membagikan `PrivateKey`.
- Simpan file konfigurasi hanya di perangkat yang dipercaya.
- Gunakan `PresharedKey` bila membutuhkan lapisan keamanan tambahan.
