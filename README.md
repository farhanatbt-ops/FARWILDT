# FARWILD – Brand Website

Website statis untuk brand sepatu hiking **FARWILD** (Go Beyond the Wild).
Dibuat untuk Tugas 1 Strategy Brand Communication.

## Struktur
- `index.html` – halaman utama (HTML + CSS + sedikit JS, tanpa build step)
- `assets/` – logo (icon, wordmark, lockup), poster kampanye, favicon
- `vercel.json` – konfigurasi Vercel

## Preview lokal
Jalankan server lokal (logo memakai CSS mask sehingga perlu http, bukan file://):

    npx serve .

## Deploy ke Vercel
1. Push repo ini ke GitHub.
2. Di vercel.com pilih **Add New → Project**, import repo.
3. Framework Preset: **Other**. Biarkan Build Command dan Output Directory kosong, lalu **Deploy**.
