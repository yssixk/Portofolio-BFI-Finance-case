# Serangan Siber terhadap BFI Finance (Mei 2023): Rekonstruksi Insiden, Analisis Hukum Siber, dan Asesmen GRC

**GRC Package v1.0** — studi kasus oleh **Yeremia Suyanto** dan **Muhammad Azzikra Rabbani**, disusun dalam konteks akademik
mata kuliah _INF517 Cybersecurity Law & Policy_, Program Studi Informatika, Universitas Pembangunan Jaya.

> **Disclaimer dan lingkup analisis**
> Repositori ini adalah analisis studi kasus independen berbasis **Open-Source Intelligence (OSINT)** dan kerangka
> Governance, Risk, and Compliance (GRC). Seluruh data berasal dari dokumen keterbukaan informasi, pernyataan resmi
> perusahaan, pemberitaan media nasional, dan teks peraturan yang tersedia untuk publik.
> Penulis **tidak memiliki akses** ke sistem, log, jaringan, atau dokumen internal BFI Finance. Tidak ada pengujian
> teknis, pemindaian, atau interaksi dengan aset organisasi. Karena itu, dokumen ini **bukan audit**, **bukan laporan
> forensik**, dan **bukan penilaian kepatuhan resmi**.
> Tidak ada data pribadi, kredensial, atau informasi rahasia yang dimuat di repositori ini.
> Penulis tidak memiliki kewenangan penyidik. Tidak ada tuduhan pidana atau perdata terhadap pihak mana pun.

## Ringkasan Kasus

Pada 21 Mei 2023, PT BFI Finance Indonesia Tbk (BFIN) mengalami serangan siber. Perusahaan mematikan sementara
sejumlah sistem utama, sehingga layanan konsumen dan sebagian kegiatan operasional terganggu. Keterbukaan informasi
kepada OJK dan Bursa Efek Indonesia disampaikan pada 24 Mei 2023. Perusahaan menyatakan belum ada indikasi kebocoran
data konsumen. Pemulihan dilakukan bertahap. Tidak ada pernyataan resmi tentang vektor serangan, jenis malware, atau
pelaku.

## Tiga Temuan Utama

1. **Dampak yang terkonfirmasi adalah gangguan ketersediaan layanan**, bukan kebocoran data. Klaim perusahaan belum
   diuji secara independen, sehingga isu kebocoran data tetap terbuka.
2. **Kebutuhan mematikan banyak sistem secara serentak adalah indikasi arsitektur.** Sistem yang saling terhubung erat
   membuat isolasi serangan hanya mungkin dengan memutus koneksi secara luas. Indikasi ini menunjuk pada kelemahan
   segmentasi dan isolasi, bukan pada penguatan pinggiran jaringan.
3. **Ada kesenjangan pelaporan yang perlu ditelaah.** Perpres 82/2022 mewajibkan pelaporan insiden IIV dalam 1x24 jam
   kepada tim tanggap insiden sektoral, sedangkan praktik yang teramati adalah pelaporan tiga hari kepada bursa dan OJK.

## Struktur Folder

| Folder | Isi | Bagian Laporan |
| --- | --- | --- |
| `01_Evidence_Register` | Register bukti 16 butir dengan tingkat validitas A/B/C, batas inferensi forensik | A (25%) |
| `02_Incident_Reconstruction` | Garis waktu 14 titik, inventaris aset terdampak | A (25%) |
| `03_Stakeholder_Impact` | Matriks pemangku kepentingan, dampak aktual vs potensial, matriks RACI | B (15%) |
| `04_Legal_Regulatory` | Pemetaan 19 baris regulasi Indonesia, analisis yurisdiksi, pemetaan materi INF517 | C (20%) |
| `05_Compliance_Controls` | Pemilihan standar, asesmen kontrol dan kesenjangan | D (20%) |
| `06_Risk_Register` | Register risiko 12 butir dengan metodologi skor L x I | D (20%) |
| `07_CAPA` | Rencana tindakan korektif dan preventif dengan PIC dan bukti verifikasi | E (20%) |
| `08_Executive_Advisory` | Ringkasan eksekutif satu halaman dan kebijakan publikasi aman | E (20%) |
| `09_Meta` | Lingkup dan etika, metodologi, daftar sumber primer | — |
| `10_Paper_and_Presentation` | Artikel JITUS, portofolio lengkap, artikel Medium, post LinkedIn, lampiran | Studi penuh |

Seluruh berkas CSV memakai **UTF-8 dengan BOM** agar langsung terbaca di Excel atau Google Sheets.

## Verifikasi Integritas

```bash
sha256sum -c SHA256SUMS.txt
```

## Sitasi

> Suyanto, Y., & Rabbani, M. A. (2026). _Serangan Siber terhadap BFI Finance (Mei 2023): Rekonstruksi Insiden,
> Analisis Hukum Siber, dan Asesmen GRC_ (GRC Package v1.0) [Repositori data]. Universitas Pembangunan Jaya.

## Lisensi

Konten analitis dilisensikan CC BY 4.0. Data mentah tetap milik sumber aslinya. Kutip sumber aslinya bila memakai ulang.
