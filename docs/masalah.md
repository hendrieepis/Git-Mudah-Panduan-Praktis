# 5. Troubleshooting Umum

## ❌ Error: "Author identity unknown"

Ini yang sering bikin bingung pertama kali, tiba-tiba muncul pas mau commit:

```
Author identity unknown

*** Please tell me who you are.

Run

  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"

fatal: unable to auto-detect email address (got 'hendri@my-pi5-athome.(none)')
```

**Penyebab:** Git belum tahu siapa kamu di komputer ini.

**Solusi:**

```bash
git config --global user.email "emailkamu@gmail.com"
git config --global user.name "Nama Kamu"
```

**Kalau masih muncul di repo berikutnya**, kemungkinannya dua:

- Ada typo waktu setup pertama kali
- Waktu setup pakai `--local` bukan `--global` tanpa sadar, jadi hanya berlaku di repo itu saja

Cek dulu:

```bash
cat ~/.gitconfig
```

Ini contoh output yang bikin bingung — sekilas terlihat sudah benar, tapi ternyata ada yang kurang:

```
hendri@my-pi5-athome:~ $ cat ~/.gitconfig
[user]
    email = emailkamu@gmail.com
    name = Hendri
hendri@my-pi5-athome:~ $
```

Nah ketahuan — `user.email` dan `user.name` sudah ada, tapi `init.defaultBranch` dan `pull.rebase` belum. Jadi warning branch name itu akan terus muncul tiap `git init` buat repo baru. Padahal sudah merasa setup-nya beres. Frustrasi kan?

Fix-nya tambahkan dua baris ini:

```bash
git config --global init.defaultBranch main
git config --global pull.rebase false
```

Cek lagi sampai hasilnya seperti ini — baru beres permanent:

```
[user]
    email = emailkamu@gmail.com
    name = Hendri
[init]
    defaultBranch = main
[pull]
    rebase = false
```

---

## ❌ Push ditolak: "fetch first"

```
! [rejected] main -> main (fetch first)
```

**Penyebab:** Remote punya commit yang belum ada di lokal. Biasanya karena kerja di komputer lain tapi lupa push, atau push dari tempat lain tapi lupa pull di sini.

**Solusi:**

```bash
git pull origin main
git push origin main
```

Kalau `git pull` malah berhenti dengan pesan `Need to specify how to reconcile divergent branches`, berarti `pull.rebase` belum di-set di komputer ini. Jalankan sekali, lalu ulangi pull dan push:

```bash
git config --global pull.rebase false
```
