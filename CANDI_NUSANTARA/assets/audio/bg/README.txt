FOLDER MUSIK LATAR — assets/audio/bg/
======================================

Letakkan file musik latar di folder ini dengan nama:

  background.mp3   ← File utama (direkomendasikan)
  background.ogg   ← Fallback untuk browser tertentu

FORMAT YANG DIDUKUNG:
  - MP3  (paling kompatibel, direkomendasikan)
  - OGG  (Vorbis, untuk Firefox/Linux)
  - M4A  (untuk Safari)

SPESIFIKASI YANG DISARANKAN:
  - Durasi     : 3–5 menit (akan di-loop otomatis)
  - Bitrate    : 128–192 kbps
  - Konten     : Musik gamelan, ambient etnik Nusantara
  - Volume     : Sudah dikontrol otomatis (fade in/out)

CARA PENGGUNAAN:
  1. Dapatkan file musik gamelan/ambient (format MP3/OGG)
  2. Rename menjadi "background.mp3"
  3. Letakkan di folder ini: assets/audio/bg/background.mp3
  4. Buka index.html — musik akan otomatis dimulai
     saat tombol "MULAI EKSPEDISI" diklik

FITUR AUDIO:
  ✅ Auto-play saat Lab Maya dibuka
  ✅ Fade in halus (3 detik) saat mulai
  ✅ Fade out halus saat di-mute
  ✅ Loop otomatis tanpa batas
  ✅ Tombol 🔊/🔇 di header untuk mute/unmute
  ✅ Fallback ke Web Audio API jika file tidak ada

SUMBER MUSIK BEBAS ROYALTI:
  - freemusicarchive.org (search: gamelan)
  - pixabay.com/music (search: gamelan, traditional)
  - musopen.org
  - jamendo.com

CATATAN:
  Jika file tidak ditemukan, aplikasi akan tetap berjalan
  normal menggunakan efek suara Web Audio API bawaan.
