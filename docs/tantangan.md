# 7. Tantangan: Pura-pura Punya Dua Komputer

Error `fetch first` paling enak dipelajari waktu tidak ada yang dipertaruhkan. Kita bikin sengaja, di satu komputer, dengan dua folder.

**Langkah 1: buat repo latihan ("rumah")**

```bash
mkdir latihan-git
cd latihan-git
git init
echo "# Latihan" > README.md
git add .
git commit -m "awal"
gh repo create latihan-git --private --source=. --push
cd ..
```

**Langkah 2: clone ke folder kedua ("kampus"), lalu push dari situ**

```bash
gh repo clone latihan-git latihan-kampus
cd latihan-kampus
echo "dari kampus" > kampus.txt
git add .
git commit -m "dari kampus"
git push
cd ..
```

**Langkah 3: kembali ke "rumah", sengaja lupa pull**

```bash
cd latihan-git
echo "dari rumah" > rumah.txt
git add .
git commit -m "dari rumah"
git push
```

Hasilnya ditolak, dan memang itu yang kita cari:

```
! [rejected]        main -> main (fetch first)
```

**Langkah 4: bereskan**

```bash
git pull --no-edit
git push
```

**Berhasil kalau** di folder `latihan-git` sekarang ada `rumah.txt` **dan** `kampus.txt`. Tidak ada yang hilang.

> **Kenapa bisa digabung otomatis?**
> Karena yang diubah file yang berbeda. Mau lebih menantang? Jalankan `git pull` di kedua folder dulu, lalu ulangi langkah 2 sampai 4, tapi kali ini ubah **baris yang sama** di `README.md`. Itu namanya conflict. Pilih isi yang benar, hapus tanda `<<<<<<<`, `=======`, dan `>>>>>>>`, lalu `git add .`, `git commit --no-edit`, dan `git push`.
