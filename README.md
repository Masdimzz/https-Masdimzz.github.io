# 🤖 Alya MD — WhatsApp Bot

Script bot WhatsApp berbasis **Node.js** yang dikelola oleh **MasDimzz** dengan struktur modular dan tampilan status berbasis canvas.

## ✨ Fitur Utama
- **Sistem Plugin Modular:** Mengatur perintah di folder `plugins/` seperti `.ping`, `.play`, `.setgoodbye`, dan `.bratvid`.
- **Canvas Statistik Server:** Menampilkan informasi sistem, prosesor, *load*, *uptime*, dan latensi menggunakan `@napi-rs/canvas`.
- **Manajemen Grup & Media:** Mendukung sambutan/perpisahan grup serta utilitas media dan stiker.

## 📁 Struktur Folder
```text
alya-md/
├── plugins/          # File perintah & fitur bot
├── lib/              # Fungsi bantuan & utilitas
├── index.js          # Entry point bot
├── .env              # Konfigurasi rahasia & variabel lingkungan
└── package.json      # Dependensi Node.js
```
## 🚀 Cara Menjalankan Bot
```bash
npm install
npm start
```
## 📋 Daftar Perintah Utama

| Perintah | Kategori | Fungsi |
| :--- | :--- | :--- |
| `.ping` | Sistem | Cek respons bot & metrik canvas server |
| `.play` | Media | Cari & unduh audio |
| `.setgoodbye` | Grup | Atur pesan keluar anggota grup |
| `.bratvid` | Stiker | Buat stiker video teks |

## 👤 Owner
- **Owner:** MasDimzz
- **GitHub:** [@Masdimzz](https://github.com/Masdimzz)
