# Batas Inferensi Forensik

## Yang dapat disimpulkan

| Indikator | Nilai teramati | Kesimpulan yang sah |
| --- | --- | --- |
| Jeda insiden ke keterbukaan informasi | 21 Mei ke 24 Mei (3 hari) | Perusahaan memerlukan waktu verifikasi sebelum mengumumkan |
| Cakupan pemutusan sistem | Beberapa sistem utama, termasuk layanan konsumen | Gangguan berskala luas |
| Pola pemulihan | Bertahap; penagihan manual pada November 2023 | Pemulihan penuh memerlukan waktu lama |
| Keterlibatan pihak ketiga | Konsultan keamanan siber dilibatkan | Kebutuhan kapabilitas eksternal diakui |

## Yang tidak dapat disimpulkan

- **Vektor akses awal.** Tidak ada laporan forensik publik.
- **Jenis malware.** Media menyebut dugaan ransomware; perusahaan tidak menyebut jenis.
- **Pergerakan lateral.** Tidak ada log internal yang tersedia.
- **Ada atau tidaknya pencurian data.** Klaim perusahaan belum diuji forensik.
- **Pembayaran tebusan.** Tidak ada konfirmasi resmi.
- **Status penyelenggara IIV.** Tidak ada dokumen publik yang menetapkan status BFI Finance.

## Mengapa batas ini penting

Analisis sumber terbuka dapat menilai **arsitektur dan kebijakan**, tetapi tidak dapat menetapkan **sebab teknis**.
Menetapkan sebab teknis tanpa log berarti mengganti bukti dengan pola umum. Pola umum ransomware berguna untuk
memilih kontrol, tetapi tidak boleh dikutip sebagai temuan investigasi.

## Data yang diperlukan untuk analisis penuh

1. Log autentikasi dan log akses aplikasi pada rentang 14 hari sebelum insiden.
2. Log jaringan internal dan catatan koneksi antar zona.
3. Citra disk dari sistem yang terdampak, dengan rantai kustodi.
4. Daftar akun layanan dan hak aksesnya.
5. Dokumen rencana tanggap insiden dan catatan simulasi.
