# steganovich.my.id (Versi Markdown)

Blog statis minimalis dark mode untuk GitHub Pages **tanpa install apa-apa di laptop**. GitHub Pages otomatis merender semua file `.md` di dalam folder `_posts/`.

## Cara Upload Pertama Kali
1. Ekstrak semua isi folder ini ke root repo `aditiatimbulus.github.io` (`_config.yml`, `index.md`, `README.md`, folder `_layouts/`, `assets/`, dan `_posts/`).
2. Jika sebelumnya ada `index.html` atau folder `posts/` versi lama di repo, hapus saja supaya tidak bentrok dengan `index.md` dan `_posts/`.
3. Push ke branch `main` (atau lewat **Add file → Upload files**). Tunggu ±1 menit sampai GitHub Pages selesai build.

## Cara Tambah Artikel Baru Nanti
Cukup buat 1 file baru di folder `_posts/` dengan nama `YYYY-MM-DD-judul-artikel.md`, misalnya `_posts/2027-01-05-picoctf-web.md`:

```markdown
---
layout: post
title: "Write-up picoCTF Web Exploitation"
date: 2027-01-05
tags: [ctf, web-exploitation]
description: "Catatan singkat penyelesaian tantangan web."
---

Halo semuanya! Di artikel ini kita membahas ...
```

Halaman depan (`index.md`) akan **otomatis** menampilkan artikel barumu. Tidak perlu edit HTML lagi!
