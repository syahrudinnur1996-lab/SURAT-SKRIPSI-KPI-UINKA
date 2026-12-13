# Aplikasi Persuratan Program Studi KPI UINKA
Aplikasi manajemen dan pembuatan surat akademik Program Studi Komunikasi dan Penyiaran Islam (KPI) Universitas Islam An-Nadwah (UINKA) Kuala Tungkal.

## Panduan Instalasi & Menjalankan Proyek:
1. Pastikan Anda telah menginstal [Node.js](https://nodejs.org/) di komputer Anda.
2. Ekstrak file zip ini, lalu buka terminal/command prompt di dalam folder proyek.
3. Instal dependensi dengan perintah:
   ```bash
   npm install
   ```
4. Jalankan mode development web:
   ```bash
   npm run dev
   ```
5. Untuk membangun aplikasi Android (menggunakan Capacitor):
   ```bash
   npm run build
   npx cap init
   npx cap add android
   npx cap sync
   npx cap open android
   ```

## Kop Surat Resmi
Pratinjau surat otomatis menggunakan kop surat Universitas Islam An-Nadwah Kuala Tungkal berdasarkan contoh dokumen resmi, termasuk identitas Fakultas Hukum dan Komunikasi Islam serta Program Studi Komunikasi dan Penyiaran Islam. Logo disimpan pada `public/logo-uinka.png`.
