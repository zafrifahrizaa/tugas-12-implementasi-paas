# Tugas 12 (Pekan 12) — Implementasi PaaS

**Materi terkait:** Platform as a Service (PaaS).

## Studi Kasus

Pengembang FoodGo ingin fokus menulis **kode aplikasi Python** tanpa mau mengurus sistem operasi server, *patching* keamanan, atau konfigurasi web server — inilah nilai jual utama PaaS dibanding IaaS (Tugas 11).

## Hasil Pengerjaan

**Nama Kelompok:** SUPREME FAMS

**Platform PaaS:** Render

**Aplikasi:** Flask sederhana menggunakan Python.

Aplikasi ini menampilkan nama kelompok dan waktu server pada halaman utama. Selain itu, tersedia endpoint `/health` untuk memeriksa apakah aplikasi berjalan dengan baik.

### Pengujian Lokal

Sebelum deployment, aplikasi sudah diuji menggunakan VS Code.

Hasil pengujian:
- Halaman utama berhasil dibuka melalui `http://127.0.0.1:5000`.
- Nama kelompok SUPREME FAMS dan waktu server berhasil ditampilkan.
- Endpoint `http://127.0.0.1:5000/health` berhasil menampilkan status `ok` dan timestamp.

### Analisis yang Wajib Ditulis

**1. Link aplikasi yang aktif dan screenshot**

- Link aplikasi Render: [Diisi setelah deployment berhasil]
- Screenshot aplikasi live: disimpan di folder `bukti/`.
- Screenshot dashboard Render: disimpan di folder `bukti/`.

**2. Tabel perbandingan tanggung jawab kelompok dan platform**

| Komponen | Tanggung Jawab Kelompok | Tanggung Jawab Platform PaaS |
|---|---|---|
| Kode aplikasi | Membuat dan memperbaiki kode Python. | Menyediakan tempat untuk menjalankan aplikasi. |
| Sistem operasi | Tidak perlu mengatur sistem operasi server. | Mengelola sistem operasi server. |
| Keamanan server | Menjaga keamanan kode dan data aplikasi. | Mengelola keamanan infrastruktur server. |
| Dependensi | Menentukan library yang dibutuhkan melalui requirements.txt. | Membantu proses instalasi dependensi saat build. |
| Web server | Menentukan perintah untuk menjalankan aplikasi. | Menyediakan lingkungan untuk menjalankan aplikasi. |
| Port | Menyesuaikan aplikasi dengan port dari environment variable. | Menyediakan pengaturan port dan akses aplikasi. |
| HTTPS | Memastikan aplikasi dan datanya digunakan dengan aman. | Menyediakan dukungan HTTPS untuk aplikasi yang dipublikasikan. |

Dari tabel tersebut, penggunaan PaaS membuat pekerjaan kelompok menjadi lebih mudah karena tidak perlu mengatur server secara manual. Kelompok tetap bertanggung jawab terhadap kode aplikasi, data, dan library yang digunakan. Sementara itu, pengelolaan infrastruktur menjadi tanggung jawab penyedia PaaS. Hal ini berkaitan dengan konsep *Shared Responsibility*.

**3. Bagaimana jika aplikasi membutuhkan library sistem operasi khusus yang tidak didukung PaaS?**

Jika aplikasi membutuhkan library atau driver khusus yang tidak tersedia di platform PaaS, aplikasi bisa mengalami kegagalan saat proses build atau dijalankan.

Hal yang bisa dilakukan adalah mencari library pengganti yang didukung oleh platform atau menggunakan konfigurasi container custom jika platform menyediakannya.

Namun, jika aplikasi membutuhkan akses langsung ke sistem operasi, driver khusus, atau konfigurasi server yang tidak diizinkan oleh PaaS, penggunaan IaaS lebih sesuai. Dengan IaaS, kelompok bisa mengatur sistem operasi dan memasang library sesuai kebutuhan, tetapi harus mengelola server dan keamanannya sendiri.

## Kesimpulan

Dari praktikum ini, kelompok SUPREME FAMS mempelajari bahwa PaaS dapat mempermudah proses deployment aplikasi karena pengembang tidak perlu mengelola server secara langsung. Pengembang bisa lebih fokus pada kode aplikasi, sedangkan pengelolaan infrastruktur dilakukan oleh penyedia platform.

**Catatan:** URL dan screenshot deployment akan dilengkapi setelah proses deployment ke Render berhasil.

## Struktur Submission

```
tugas-12-implementasi-paas/
├── README.md      # Link aplikasi aktif + analisis
├── JURNAL.md       # Kendala saat deploy (error build, dsb)
├── app/
│   ├── app.py
│   └── requirements.txt
└── bukti/          # Screenshot aplikasi live + dashboard platform PaaS
```

## Rubrik Penilaian (Tugas 12)

| Komponen | Bobot | Kriteria |
|---|---|---|
| Aplikasi berhasil di-deploy & aktif | 40% | Link diakses dosen/asisten dan benar-benar berfungsi saat penilaian |
| Analisis tanggung jawab PaaS vs IaaS | 30% | Perbandingan konkret, bukan definisi umum |
| Bukti proses deploy | 15% | Screenshot dashboard platform, log build |
| Proses & kontribusi kelompok | 15% | `JURNAL.md`, commit history |

## Batasan Penggunaan AI (Level 2)

Kebijakan **Level 2 (AI Assisted Idea Generation & Structuring)** berlaku — lihat [`../RUBRIK-UMUM.md`](../RUBRIK-UMUM.md). Boleh bertanya ke AI langkah umum deploy ke platform PaaS untuk orientasi awal; **tidak boleh** meminta AI menuliskan isi `# TODO` di `app/app.py` atau menuliskan analisis akhir tanggung jawab PaaS vs IaaS. Catat pemakaian AI di "Log Penggunaan AI" pada `JURNAL.md`.

- Karena hasil akhirnya adalah link publik yang bisa dicek langsung, dosen/asisten akan mengakses aplikasi kalian **secara langsung saat penilaian** — pastikan tetap aktif (tidak di-sleep karena tidak dipakai lama, atau kalian tahu cara membangunkannya) sampai jadwal penilaian selesai.
- `JURNAL.md` wajib mencatat langkah konfigurasi apa saja yang dilakukan di dashboard platform (bukan cuma "klik deploy") beserta screenshot tiap langkah penting di `bukti/`.
