# 2. Generate Credential GitHub

Sebelum bisa push ke GitHub, komputer kamu perlu punya "tanda pengenal" yang dikenali GitHub. Tanpa ini, setiap kali push akan diminta username dan password — lama-lama menyebalkan.

Solusinya pakai **SSH key** — daftar sekali, setelah itu push tanpa ditanya password lagi selamanya.

> **Kenapa SSH lebih enak?**
> Push berikutnya tidak perlu password, tapi tetap aman. GitHub hanya menyimpan *public key*, sedangkan *private key* tidak pernah keluar dari komputermu. Kalau komputernya hilang atau tidak dipakai lagi, hapus saja key-nya di GitHub, tanpa perlu ganti password akun.
>
> Di komputer yang dipakai bersama (misalnya di lab), isi passphrase saat membuat key, atau hapus key-nya setelah selesai.

**Langkah 1 — Generate SSH key:**

```bash
ssh-keygen -t ed25519 -C "emailkamu@gmail.com"
```

Di komputer pribadi, tekan Enter saja untuk semua pertanyaan (path default, passphrase kosong). Nanti terbuat dua file di `~/.ssh/`:

- `id_ed25519` → private key (jangan dibagikan ke siapapun)
- `id_ed25519.pub` → public key (ini yang didaftarkan ke GitHub)

**Langkah 2 — Tambahkan key ke SSH agent:**

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

**Langkah 3 — Lihat public key, lalu copy:**

```bash
cat ~/.ssh/id_ed25519.pub
```

Salin hasilnya — mulai dari `ssh-ed25519 ...` sampai akhir.

**Langkah 4 — Daftarkan ke GitHub:**

- Login ke GitHub
- Klik foto profil (pojok kanan atas) → **Settings**
- Pilih **SSH and GPG keys** → klik **New SSH key**
- Paste public key tadi, klik **Add SSH key**

**Langkah 5 — Test koneksi:**

```bash
ssh -T git@github.com
```

Kalau sukses, muncul:

```
Hi usernamekamu! You've successfully authenticated, but GitHub does not provide shell access.
```

Setelah ini, setiap push tidak akan minta password lagi.
