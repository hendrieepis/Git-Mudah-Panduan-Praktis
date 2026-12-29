# 1. Setup Awal (Lakukan Sekali Saja)

Sebelum bisa pakai git, kamu perlu kasih tahu siapa kamu. Ini dilakukan **satu kali per komputer/perangkat**.

```bash
git config --global user.email "emailkamu@gmail.com"
git config --global user.name "Nama Kamu"
git config --global init.defaultBranch main
git config --global pull.rebase false
```

Verifikasi hasilnya:

```bash
cat ~/.gitconfig
```

Output yang benar:

```
[user]
    email = emailkamu@gmail.com
    name = Nama Kamu
[init]
    defaultBranch = main
[pull]
    rebase = false
```

> **Kenapa perlu `init.defaultBranch main`?**
> Setiap kali buat repo baru dengan `git init`, Git perlu tahu nama branch pertamanya apa. Kalau belum di-set, warning akan muncul di tiap repo baru yang kamu buat di komputer ini. Set sekali, beres permanent.

> **Kenapa perlu `pull.rebase false`?**
> Kalau komputermu dan GitHub sama-sama punya commit baru, Git perlu tahu cara menyatukannya. Kalau belum di-set, `git pull` berhenti dengan pesan `fatal: Need to specify how to reconcile divergent branches`. Dengan setelan ini, `git pull` langsung menggabungkan keduanya (merge).
