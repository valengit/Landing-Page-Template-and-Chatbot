🧘 Landing Page Kesehatan Mental dengan Chatbot Psikolog AI

Proyek ini adalah demonstrasi integrasi layanan Kecerdasan Buatan (AI) yang terpersonalisasi ke dalam antarmuka web modern yang responsif. Laman landas (Landing Page) ini berfungsi sebagai portal informasi kesehatan mental, dilengkapi dengan chatbot yang dapat diakses melalui tombol mengambang di pojok kanan bawah.

🌟 Fitur Utama Proyek

Integrasi AI Kustom: Menggunakan Gemini 2.5 Flash API dengan System Instruction yang ketat, sehingga chatbot berperan sebagai Psikolog Profesional yang tenang, empatik, dan suportif.

Persona Spesifik: Berbeda dari web AI umum, chatbot ini dipersonalisasi untuk memberikan validasi emosional dan saran praktis, bukan jawaban faktual.

Desain Responsif: Landing page dan chatbot dirancang menggunakan Tailwind CSS agar berfungsi dengan baik di perangkat mobile maupun desktop.

Self-Contained: Seluruh proyek (HTML, CSS, JS, dan logika AI) berada dalam satu file HTML tunggal (landing_page_with_chatbot.html), mempermudah deployment dan review.

🛠️ Teknologi yang Digunakan

Model Inti: Gemini 2.5 Flash API (melalui JavaScript Fetch API)

Bahasa: HTML, JavaScript (Vanilla JS)

Styling: Tailwind CSS (via CDN)

🚀 Cara Menjalankan Proyek

Untuk menjalankan chatbot ini dan melihat fungsinya (karena Canvas tidak menyediakan Kunci API), Anda harus melakukan konfigurasi berikut:

Dapatkan API Key:

Daftar dan buat Kunci API Gemini Anda dari Google AI Studio.

Konfigurasi Kunci API:

Buka file landing_page_with_chatbot.html.

Cari variabel const apiKey = ""; di bagian <script> (sekitar baris 330).

Masukkan Kunci API Anda di antara tanda kutip ganda.

const apiKey = "PASTE_KUNCI_API_ANDA_DI_SINI"; 


Buka di Browser: Buka landing_page_with_chatbot.html langsung di browser Anda. Klik tombol mengambang di kanan bawah untuk memulai sesi chat.

💡 Konsep Penting (Untuk Reviewer Teknis)

Proyek ini menyoroti praktik terbaik dalam integrasi AI:

System Instruction: Kode menggunakan systemPrompt untuk memastikan AI mempertahankan persona psikolog yang diinginkan.

Manajemen Konteks: Variabel chatHistory digunakan untuk mengirimkan seluruh riwayat percakapan dalam setiap panggilan API, memungkinkan AI mengingat konteks percakapan.

Exponential Backoff: Logika fetchWithBackoff diimplementasikan untuk menangani kegagalan koneksi API, meningkatkan keandalan aplikasi front-end.
