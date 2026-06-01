# Font Awesome Offline Setup

Folder ini belum berisi file Font Awesome.

Untuk membuat icon Font Awesome bekerja offline, kamu perlu menaruh:
- all.min.css
- folder webfonts/*

ke path berikut:
- css/fontawesome/all.min.css
- css/fontawesome/webfonts/*

Setelah itu, ganti semua link CDN di file .html menjadi:
<link rel="stylesheet" href="css/fontawesome/all.min.css">

