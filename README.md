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
