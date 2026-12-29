# Git Mudah — Panduan Praktis untuk Mahasiswa

> Panduan ini fokus ke workflow sehari-hari: setup sekali, pakai terus. Tidak perlu hafal semua perintah git — cukup yang sering dipakai.

![Git dan GitHub dari nol, tanpa folder final_fix_banget](gambar/git-dari-nol.png)

Pernah punya folder seperti ini?

```
lampu_final.zip
lampu_final_fix.zip
lampu_final_fix_banget.zip
```

Pas mau upload ke ESP32, malah bingung sendiri. **Yang terbaru itu yang mana?**

Atau ini: semalam di rumah kodenya sudah jalan. Sampai di kampus, yang ada malah versi minggu lalu. Flashdisknya? Ketinggalan.

## Kenapa ini menarik?

- **Foldernya cukup satu.** Semua versi lama tetap tersimpan di dalamnya.
- **Lanjut kerja di komputer mana pun**, tanpa flashdisk.
- **Push tanpa ditanya password** setiap kali.
- **Repo baru cukup satu perintah**, tanpa bolak-balik ke browser.

## Masalahnya: file yang dikirim-kirim itu saling timpa

- **Saling timpa.** Kamu menambah sensor, temanmu menambah layar, di file yang sama. Begitu file temanmu yang dipakai, kerjaanmu hilang.
- **Tidak ada jejak.** Kemarin jalan, hari ini mati. Siapa yang mengubah, dan apa yang diubah?
- **Digabung di malam terakhir.** Semuanya baru ketahuan bentrok waktu besok sudah dikumpulkan.

## Cara yang biasa dipakai

| Cara | Bagusnya | Kurangnya |
|--------|------|-----------|
| Flashdisk | tidak perlu internet | ketinggalan, hilang, dan versinya tidak jelas |
| Kirim zip lewat WhatsApp | semua orang bisa | filenya banyak, tidak tahu mana yang terbaru |
| Google Drive atau sejenisnya | sinkron otomatis, cocok untuk dokumen | kurang cocok untuk kode: susah melihat baris mana yang berubah dan kenapa |
| **Git dan GitHub** | setiap perubahan ada catatannya, dan bisa digabung | perlu belajar dulu di awal |

## Idenya: satu tempat bertemu, semua komputer mengambil dari situ

![Blok diagram cara kerjanya](gambar/alur.svg)

Di dalam satu komputer, urutannya begini:

![Urutan ubah, add, commit, push](gambar/urutan.svg)


## Kenapa Panduan Ini Ada

Jujur, ini lahir dari frustrasi sendiri.

Pertama kali pakai git, semua terasa membingungkan. Buat repo baru saja harus buka browser, login GitHub, klik sana-sini, copy URL, balik ke terminal, paste. Belum lagi kalau lupa setup nama dan email — tiba-tiba commit gagal dengan pesan error yang tidak jelas. Atau panik karena kerja di kampus, balik ke rumah, eh file di komputer rumah masih versi lama.

Lama-lama ketemu solusi satu per satu. VSCode ternyata bisa publish repo langsung. Eh, ternyata ada `gh` yang lebih simpel lagi. Ternyata masalah multi-komputer itu cuma soal disiplin `pull` dan `push`.

Masalahnya, semua penemuan itu tersebar — dari Stack Overflow, dari forum, dari coba-coba sendiri. Tidak ada satu tempat yang ceritanya runut dari nol sampai bisa jalan lancar.

Panduan ini adalah kumpulan hal-hal yang **harusnya diketahui dari awal** — supaya kamu tidak perlu frustrasi dulu baru nemu jawabannya.

[Mulai: Yang disiapkan](persiapan.md){ .tombol }
