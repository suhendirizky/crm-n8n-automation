# Sistem CRM Otomatis dengan n8n

Alur otomatis dari form web sampai laporan mingguan: data calon pelanggan dirapikan, dinilai prioritasnya, dicatat di Notion, lalu ditindaklanjuti lewat email dan Telegram tanpa input manual dari admin.

> Proyek portofolio (sampel). Nama bisnis pada email masih berupa placeholder `[NAMA BISNIS]` karena sistem ini belum dipakai oleh bisnis nyata.

## Demo

- Video demo: https://drive.google.com/file/d/1KfuqS1Rb30iyl70Lbr7liOfE6I9-h-Od/view?usp=sharing
- Screenshot: lihat folder `screenshots/`

## Masalah yang diselesaikan

Pada bisnis kecil, data calon pelanggan sering tercecer dan follow-up terlambat atau terlupa. Sistem ini mencatat setiap lead secara otomatis, menentukan siapa yang paling perlu dihubungi lebih dulu, dan mengingatkan admin tanpa pekerjaan manual.

## Cara kerja

1. **Form web** mengirim data ke webhook n8n.
2. **Rapikan dan skor.** Nomor WhatsApp dinormalkan ke format 62..., lalu lead dinilai Hot, Warm, atau Cold dengan aturan berbasis kode (anggaran dan waktu mulai).
3. **Cek data ganda** di Notion berdasarkan email dan nomor WhatsApp.
4. **Ringkasan AI.** Google Gemini merangkum kebutuhan calon pelanggan. Bila gagal, sistem mencoba ulang lalu memakai teks cadangan.
5. **Simpan ke Notion** sebagai kartu lead.
6. **Notifikasi.** Email otomatis sesuai prioritas, dan alarm Telegram untuk Hot Lead.
7. **Follow-up pagi.** Setiap hari pukul 09.00, lead yang belum dihubungi lebih dari 24 jam menerima email follow-up. Statusnya menjadi `Auto Follow-up`.
8. **Laporan mingguan.** Setiap Senin pukul 08.00, ringkasan 14 hari terakhir dikirim ke Telegram.
9. **Notifikasi error.** Workflow terpisah mengirim pesan Telegram ke engineer bila ada workflow yang gagal.

## Teknologi

n8n (self-hosted), Notion, Gmail, Telegram Bot, Google Gemini API, JavaScript dasar (Code node), JSON, HTML dan JavaScript untuk form.

## Keputusan desain

- **Kode memegang skor, AI hanya merangkum.** Prioritas dihitung dengan aturan yang konsisten dan bisa diuji, bukan ditebak AI.
- **AI bersifat opsional.** Bila Gemini gagal (misalnya error 503 karena permintaan tinggi), workflow tetap berjalan dengan teks cadangan.
- **Tidak ada data ganda.** Pengecekan dilakukan sebelum menyimpan ke Notion.
- **Tidak ada follow-up ganda.** Penanda diisi setelah email berhasil terkirim.
- **Status yang jujur.** `Auto Follow-up` (dikirim otomatis) dipisahkan dari `Contacted` (sudah dihubungi manusia).

## Isi repository

```
workflows/        file JSON workflow n8n (01 sampai 04)
landing-page/     form pengisian lead
screenshots/      tangkapan layar alur dan hasil
```

## Cara memasang

1. Impor setiap file di `workflows/` ke n8n (Workflows > Import from file).
2. Buat database Notion dengan kolom: Name, Email, No. WhatsApp, Anggaran, Waktu Mulai, Kebutuhan, Prioritas, Status, Ringkasan, Follow Up Dikirim.
3. Buat kredensial di n8n: Notion, Gmail, Telegram, dan Header Auth untuk Gemini (nama header `x-goog-api-key`).
4. Isi ID database Notion dan chat ID Telegram pada node terkait.
5. Pada `landing-page/index.html`, ganti `ISI_URL_WEBHOOK_N8N` dengan URL webhook produksi.
6. Aktifkan workflow, dan hubungkan workflow notifikasi error lewat Settings > Error workflow.

File workflow tidak berisi kunci API. Semua kredensial dibuat sendiri di n8n.

## Keterbatasan

- Email follow-up dari AI terkirim tanpa persetujuan manusia.
- WhatsApp belum terhubung ke sistem.
- Perlindungan spam pada form masih sederhana (honeypot).

## Pengembangan berikutnya

- Persetujuan manual sebelum email follow-up terkirim.
- Integrasi WhatsApp.
- Dasbor ringkas untuk pipeline.

## Kontak

Rizky Pernanda Suhendi · suhendirizky56@gmail.com · www.linkedin.com/in/rizky-pernanda-suhendi-b5425a252
