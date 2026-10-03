# 🚀 AI Chat Assistant DIA - Project Dokumentasi
Proyek ini merupakan aplikasi web interaktif **AI Chat Assistant** yang dikembangkan oleh tim sebagai bagian dari kompetisi kecerdasan buatan (**AI Competition**). Web ini menggabungkan visual imersif berbasis grafis 3D dengan agen kecerdasan buatan otonom yang responsif.
---## 🌟 Fitur Utama* **Interactive 3D Particle Background**: Menggunakan pustaka grafis Three.js untuk menciptakan latar belakang partikel yang dinamis, bergerak, dan merespons perubahan ukuran layar (*responsive resize*).* **Integrated AI Chatbot**: Fitur obrolan AI pintar yang tersemat secara mulus (*inline widget*) ke dalam layout halaman web tanpa mengganggu visual utama.* **Modern & Glassmorphism UI**: Desain antarmuka gelap (*dark mode*) futuristik dengan efek bayangan neon biru dan *backdrop blur* (efek kaca transparan).
---## 🛠️ Arsitektur & Teknologi### 1. Front-End (Sisi Klien)* **HTML5 & CSS3**: Digunakan untuk menyusun struktur semantik halaman (`dia.html`) dan memberikan animasi transisi (*Keyframes Floating & FadeIn*).
* **Three.js**: Pustaka JavaScript 3D tingkat tinggi yang memproses rendering *canvas WebGL* untuk menciptakan visualisasi 5.000 titik partikel (`BufferGeometry`) secara *real-time*.
### 2. Back-End AI (Integrasi Chatling)Sistem kecerdasan buatan pada aplikasi ini didukung penuh oleh platform **Chatling.ai**. Chatling bertindak sebagai orkestrator agen AI yang menghubungkan antarmuka pengguna dengan model bahasa besar (*Large Language Model*).
---## ⚙️ Pengaturan & Konfigurasi Chatling AI
Aplikasi ini menggunakan integrasi widget berbasis data spesifik dengan rincian konfigurasi berikut:
* **Jenis Agen**: *AI Agent / Chatbot* otonom berbasis instruksi kustom.* **Model AI**: GPT 5.1 (Menyediakan kemampuan penalaran tinggi untuk memproses konteks percakapan pengguna).
* **Metode Tampilan**: `page_inline` (Widget tertanam langsung di dalam elemen `<div>` lokal, bukan sebagai tombol melayang di pojok layar).
* **ID Repositori Widget**: `3293923537`
### Langkah-langkah Deployment Chatling ke Web:1. **Inisialisasi Agen**: Membuat entitas chatbot baru di dasbor Chatling dan mengonfigurasi instruksi sistem (*System Prompt*).
2. **Kustomisasi Widget**: Mengatur tema warna gelap (Aksen *Primary* hitam `#000000` / putih `#FFFFFF`) serta mengatur pesan sambutan (*Greeting Messages*).3. **Pengaturan Mode Tampilan**: Mengubah tipe tampilan dari *Floating Chat* menjadi **Inline** agar masuk ke dalam kontainer HTML.
4. **Penyematan Kode**: Memasukkan objek konfigurasi `window.chtlConfig` dan memuat pustaka skrip eksternal Chatling (`https://chatling.ai`) ke dalam file `dia.html`.
---## 🔄 Alur Kerja Sistem (Workflow)

[ Pengguna Membuka Web ]
│
▼
[ Memuat HTML/CSS ] ───► [ Loop Animasi Three.js Merender Partikel 3D ]
│
▼
[ Script Chatling Dimuat ]
│
▼
[ Pencarian Elemen ]
│
▼
[ Widget AI Muncul di Layar & Siap Digunakan ]
│
┌───────┴───────┐
▼ ▼
[ Input Chat ] ──► [ Request dikirim ke Server Chatling (API) ]
│
▼
[ Diproses oleh Model GPT 5.1 ]
│
▼
[ Respons Teks Dikembalikan dan Ditampilkan di UI Chat ]


1. **Inisialisasi Sisi Klien**: Saat halaman web dibuka, peramban memuat elemen visual, teks *header*, serta langsung mengaktifkan loop animasi Three.js untuk merender partikel 3D pada objek `<canvas>`.
2. **Koneksi Widget**: Kode JavaScript eksternal milik Chatling berjalan secara asinkron (`async`) untuk meminta otentikasi kecerdasan buatan ke server menggunakan ID `3293923537`.
3. **Penyematan Komponen**: Setelah ID terverifikasi, skrip Chatling secara otomatis menyuntikkan (*inject*) komponen antarmuka ruang obrolan (*Chat UI*) ke dalam elemen `<div id="chtl-inline-bot">`.
4. **Siklus Percakapan (Message Loop)**: Ketika pengguna mengetik pesan dan menekan tombol kirim, teks dikirim ke server Chatling. Mesin AI (GPT 5.1) memproses pesan tersebut berdasarkan basis pengetahuan dan instruksi perilaku (*behavioral rules*) yang telah ditentukan di dasbor, lalu mengembalikan jawaban dalam hitungan milidetik secara interaktif.