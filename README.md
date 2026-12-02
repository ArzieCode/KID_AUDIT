# Log Audit Koperasi Mahasiswa

UAS Keamanan dan Integritas Data, Semester Gasal 2026/2027, Sains Data UNESA.

Sistem log audit transaksi simpan-pinjam yang berlapis: hash chain SHA-256, HMAC-SHA256 per entri, Merkle tree per batch, dan tanda tangan Ed25519 (atau RSA-PSS) pada root setiap checkpoint. Sistem diserang sendiri dengan sembilan skenario, lalu diukur tingkat deteksinya.

## Isi repositori

| Berkas | Keterangan |
| --- | --- |
| `Proyek_KID_2026_-_Audit_log.ipynb` | Notebook utama berisi seluruh kode, serangan, dan analisis |
| `requirements.txt` | Daftar library |
| `grafik1_deteksi.png` | Matriks deteksi tujuh serangan dasar |
| `grafik2_waktu.png` | Waktu verifikasi penuh dibanding bukti satu entri |
| `grafik3_deteksi_acak.png` | Tingkat deteksi dari serangan acak berulang |
| `grafik4_deteksi_lanjut.png` | Matriks deteksi sembilan serangan dengan registri dan jangkar |
| `bukti_audit/asli` dan `bukti_audit/disunting` | Contoh berkas log, checkpoint, dan public key |

## Cara menjalankan

```
pip install -r requirements.txt
jupyter notebook Proyek_KID_2026_-_Audit_log.ipynb
```

Isi `NOMOR_KELOMPOK` dan `ANGGOTA` pada sel pertama, lalu pilih **Run All**. Seluruh notebook selesai sekitar setengah menit.

## Fitur tambahan

1. **Laporan audit dan skor integritas**: keputusan valid atau tidak valid, nomor baris bermasalah dalam bentuk rentang, dan status tiap batch.
2. **Berkas di disk dan paket bukti satu transaksi**: verifikator hanya memegang public key. Satu transaksi dapat dibuktikan dengan paket sekitar 1,4 KB tanpa membaca seluruh log.
3. **Registri kunci**: rotasi kunci, pencabutan kunci bocor, dan private key tersimpan terenkripsi sandi.
4. **Jangkar checkpoint**: menutup celah pemotongan batch penuh beserta checkpoint-nya.
5. **Uji acak berulang**: tingkat deteksi dari banyak posisi serangan acak dengan batas bawah Wilson 95 persen.

## Skenario serangan

| Kode | Serangan | V-hash | V-hmac | V-ttd |
| --- | --- | --- | --- | --- |
| A1 | Mengubah nilai satu baris | terdeteksi | terdeteksi | terdeteksi |
| A2 | Menghapus satu baris | terdeteksi | terdeteksi | terdeteksi |
| A3 | Menyisipkan baris palsu | terdeteksi | terdeteksi | terdeteksi |
| A4 | Menukar dua baris | terdeteksi | terdeteksi | terdeteksi |
| A5 | Ubah baris dan hitung ulang rantai | lolos | terdeteksi | terdeteksi |
| A6 | Kunci HMAC bocor | lolos | lolos | terdeteksi |
| A7 | Truncation | lolos | lolos | terdeteksi |
| A8 | Rollback batch penuh dan checkpoint-nya | lolos pada V-ttd dan V-registri | | terdeteksi oleh V-jangkar |
| A9 | Checkpoint dipalsukan dengan kunci lama yang dicabut | lolos pada V-ttd tanpa registri | | terdeteksi oleh V-registri |

## Konfigurasi yang dipakai

Seed `NOMOR_KELOMPOK * 1000 + 42`, 5.000 entri, batch 1.000 entri, tanda tangan Ed25519. Ubah `KONFIG` di notebook untuk variasi lain.
