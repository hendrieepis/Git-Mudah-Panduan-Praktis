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

```mermaid
flowchart TD
  A["Komputer di rumah"] -->|git push| G["GitHub"]
  G -->|git pull| B["Komputer di kampus"]
  B -->|git push| G
  G -->|git pull| A
```

Di dalam satu komputer, urutannya begini:

```mermaid
flowchart TD
  A["Ubah file"] -->|git add| B["Dipilih untuk disimpan"]
  B -->|git commit| C["Tersimpan di komputer, ada catatannya"]
  C -->|git push| D["Sampai di GitHub"]
```

---

## Kenapa Panduan Ini Ada

Jujur, ini lahir dari frustrasi sendiri.

Pertama kali pakai git, semua terasa membingungkan. Buat repo baru saja harus buka browser, login GitHub, klik sana-sini, copy URL, balik ke terminal, paste. Belum lagi kalau lupa setup nama dan email — tiba-tiba commit gagal dengan pesan error yang tidak jelas. Atau panik karena kerja di kampus, balik ke rumah, eh file di komputer rumah masih versi lama.

Lama-lama ketemu solusi satu per satu. VSCode ternyata bisa publish repo langsung. Eh, ternyata ada `gh` yang lebih simpel lagi. Ternyata masalah multi-komputer itu cuma soal disiplin `pull` dan `push`.

Masalahnya, semua penemuan itu tersebar — dari Stack Overflow, dari forum, dari coba-coba sendiri. Tidak ada satu tempat yang ceritanya runut dari nol sampai bisa jalan lancar.

Panduan ini adalah kumpulan hal-hal yang **harusnya diketahui dari awal** — supaya kamu tidak perlu frustrasi dulu baru nemu jawabannya.

---

## Daftar Isi

1. [Setup Awal (Lakukan Sekali Saja)](#1-setup-awal-lakukan-sekali-saja)
2. [Generate Credential GitHub](#2-generate-credential-github)
3. [Buat Repo Baru — Dari VSCode sampai Nemu gh](#3-buat-repo-baru--dari-vscode-sampai-nemu-gh)
4. [Kerja di Banyak Komputer](#4-kerja-di-banyak-komputer)
5. [Troubleshooting Umum](#5-troubleshooting-umum)
6. [Referensi Cepat](#6-referensi-cepat)
7. [Tantangan: Pura-pura Punya Dua Komputer](#7-tantangan-pura-pura-punya-dua-komputer)
8. [Lanjut ke Mana?](#8-lanjut-ke-mana)

---

## Yang Disiapkan

| Yang perlu ada | Cara mengeceknya |
|--------|------|
| Git | ketik `git --version`. Belum ada? Pasang dari [git-scm.com](https://git-scm.com/downloads) |
| Akun GitHub | daftar gratis di [github.com](https://github.com/signup) |
| Terminal | di Windows, pakai **Git Bash**, ikut terpasang bersama Git |
| VSCode | opsional, untuk [bagian 3](#3-buat-repo-baru--dari-vscode-sampai-nemu-gh) |

---

## 1. Setup Awal (Lakukan Sekali Saja)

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

---

## 2. Generate Credential GitHub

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

---

## 3. Buat Repo Baru — Dari VSCode sampai Nemu `gh`

### Awalnya: cara resmi dari GitHub

Waktu pertama kali mau push repo baru, GitHub sendiri yang kasih instruksi ini:

```bash
echo "# nama-repo" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin git@github.com:usernamekamu/nama-repo.git
git push -u origin main
```

Tapi sebelum bisa jalankan itu semua, kamu harus buka browser dulu — login GitHub, klik "New repository", isi nama repo, klik Create, copy SSH URL-nya, balik ke terminal, paste ke `git remote add origin`. Baru deh jalankan perintah di atas.

Ribet? Iya. Tapi ya itulah cara "resminya" — dan hampir semua tutorial di internet masih mengajarkan cara ini sampai sekarang.

---

### Ketemu jalan pintas pertama: VSCode

Sampai ketemu solusi yang lebih praktis: **VSCode**. Setelah `git init`, `git add .`, `git commit`, tinggal jalankan:

```bash
code .
```

Masuk VSCode, klik icon Source Control (icon bercabang di sidebar kiri), lalu klik **Publish to GitHub**. Nanti muncul pilihan nama repo (biasanya diambil otomatis dari nama folder) dan opsi public atau private. Klik, selesai — repo langsung terbuat dan ter-push.

Lumayan praktis. Tidak perlu buka browser, tidak perlu copy-paste URL.

---

### Tapi ternyata masih ada yang lebih simpel: `gh`

Masalahnya, pakai VSCode berarti harus switch dulu dari terminal ke GUI, hanya untuk satu langkah itu saja. Kalau lagi asyik di terminal, ini sedikit ganggu flow.

Ternyata ada tool namanya **GitHub CLI** (`gh`) yang melakukan hal yang sama persis seperti yang VSCode lakukan di balik layar — tapi langsung dari terminal, tanpa buka VSCode atau browser sama sekali.

**Install sekali:**

```bash
sudo apt install gh                  # Linux (Debian, Ubuntu, Raspberry Pi OS)
winget install --id GitHub.cli       # Windows
brew install gh                      # macOS
```

Di Windows, tutup lalu buka lagi terminalnya setelah instalasi, supaya perintah `gh` dikenali.

**Login `gh` sekali:**

```bash
gh auth login
```

Nanti muncul prompt interaktif seperti ini — gunakan tombol panah untuk navigasi, Enter untuk pilih:

```
? What account do you want to log into?
> GitHub.com
  GitHub Enterprise Server
```
Pilih `GitHub.com`.

```
? What is your preferred protocol for Git operations on this host?
> HTTPS
  SSH
```
Pilih `SSH` kalau kamu sudah punya SSH key (disarankan, lihat [bagian 2](#2-generate-credential-github)). Kalau belum yakin, pilih `HTTPS` saja dulu, aman.

```
? Upload your SSH public key to your GitHub account? /home/hendri/.ssh/id_ed25519.pub
```
Kalau muncul ini (berarti SSH key sudah ada), tekan Enter untuk upload otomatis ke GitHub.

```
? Title for your SSH key: GitHub CLI
```
Ini nama label SSH key-nya di GitHub. Biarkan default, tekan Enter.

```
? How would you like to authenticate GitHub CLI?
> Login with a web browser
  Paste an authentication token
```
Pilih `Login with a web browser`.

Terminal akan menampilkan **kode 8 karakter**:

```
! First copy your one-time code: E234-28DC
Press Enter to open github.com in your browser...
```

Tekan Enter, browser otomatis terbuka ke **github.com/login/device**. Masukkan kodenya, klik Authorize. Balik ke terminal — kalau sukses muncul:

```
✓ Authentication complete.
✓ Configured git protocol
✓ SSH key already existed on your GitHub account: /home/hendri/.ssh/id_ed25519.pub
✓ Logged in as usernamekamu
```

Sudah authenticated dan siap dipakai.

---

**Sebelum `git add .`: buat `.gitignore` dulu**

`git add .` mengambil **semua** file di folder. Kalau di dalamnya ada password Wi-Fi atau API key, dan repo-nya public, semua orang bisa membacanya. File yang tidak boleh ikut ditulis di `.gitignore`.

Untuk project ESP32, pisahkan dulu password ke file `secrets.h`, lalu isi `.gitignore` seperti ini:

```
secrets.h
build/
.pio/
```

Cek dengan `git status` sebelum commit. Kalau `secrets.h` tidak muncul di daftar, berarti aman.

> ⚠️ **Password telanjur ter-push?**
> Segera ganti password-nya. Menghapus file saja tidak cukup, karena isinya masih ada di riwayat commit.

---

**Setelah itu, workflow buat repo baru jadi semudah ini:**

```bash
git init
git add .
git commit -m "first commit"
gh repo create nama-repo --public --source=. --push
```

Satu perintah `gh repo create` — repo otomatis terbuat di GitHub dan langsung ter-push.

> ⚠️ **Jangan sampai kebalik urutannya!**
> `gh repo create --push` butuh minimal satu commit. Kalau dipanggil sebelum `git commit`, akan error:
> ```
> `--push` enabled but no commits found
> ```
> Selalu pastikan sudah `git commit` dulu sebelum `gh repo create`.

> ⚠️ **`gh auth login` harus dilakukan di tiap komputer baru**
> Sama seperti `git config --global`, login `gh` tidak otomatis tersync ke komputer lain. Kalau lupa login dan langsung jalankan `gh repo create`, akan muncul:
> ```
> HTTP 401: Requires authentication
> Try authenticating with:  gh auth login
> ```
> Solusinya jalankan `gh auth login` dulu, baru ulangi perintah `gh repo create`.

**Contoh nyata** — kamu punya folder `esp32-sensor-suhu`, dan `.gitignore`-nya sudah dibuat:

```bash
cd esp32-sensor-suhu
git init
git add .
git status                # pastikan secrets.h tidak ikut
git commit -m "first commit"
gh repo create esp32-sensor-suhu --public --source=. --push
```

Kalau sukses, output-nya seperti ini:

```
✓ Created repository usernamekamu/esp32-sensor-suhu on GitHub
  https://github.com/usernamekamu/esp32-sensor-suhu
✓ Added remote git@github.com:usernamekamu/esp32-sensor-suhu.git
✓ Pushed commits to git@github.com:usernamekamu/esp32-sensor-suhu.git
```

Repo sudah online dan tidak perlu `git push` lagi — sudah ter-push sekaligus.

---

## 4. Kerja di Banyak Komputer

Ini skenario yang sangat umum, dan kalau belum tahu caranya bisa bikin frustrasi.

Misalnya kamu mulai project di **Pi rumah**, sudah lumayan jauh progressnya. Besok berangkat kampus, mau lanjut kerja di sana. Bagaimana caranya supaya kerjaan di rumah bisa dilanjut di kampus — tanpa copy-paste lewat flashdisk atau kirim file lewat WhatsApp?

Jawabannya: **push dulu sebelum pergi, pull dulu sebelum mulai**.

### Pola dasar — wajib diingat

```
Mau mulai kerja  →  git pull
Selesai kerja    →  git add . && git commit -m "pesan" && git push
```

### Skenario lengkap

**Situasi:**
- 🏠 Single Board Computer (Raspberry Pi 5) di rumah — selanjutnya disebut **Pi5** — tempat kamu mulai project
- 🏫 Komputer di kampus → mau lanjut kerja di sana

---

**🏠 Di Pi5 rumah — sebelum berangkat kampus:**

```bash
git add .
git commit -m "progress: selesai bagian sensor DHT22"
git push origin main
```

Pastikan semua perubahan sudah ter-push sebelum pergi.

---

**🏫 Di komputer kampus — pertama kali (belum pernah clone di sini):**

```bash
git clone git@github.com:usernamekamu/nama-repo.git
cd nama-repo
```

Alamat `git@github.com:...` ini memakai SSH key, jadi komputer kampus juga harus sudah punya SSH key sendiri (lihat [bagian 2](#2-generate-credential-github)). Kalau waktu `gh auth login` kamu memilih HTTPS, pakai alamat `https://github.com/usernamekamu/nama-repo.git`.

Lanjut kerja seperti biasa.

---

**🏫 Di komputer kampus — sudah pernah clone sebelumnya:**

```bash
cd nama-repo
git pull origin main
```

Selalu pull dulu sebelum mulai kerja, untuk mengambil perubahan terbaru dari Pi5.

---

**🏫 Di komputer kampus — setelah selesai kerja:**

```bash
git add .
git commit -m "tambah kalibrasi sensor di lab kampus"
git push origin main
```

---

**🏠 Balik ke Pi5 rumah:**

```bash
cd nama-repo
git pull origin main
```

Semua perubahan dari kampus langsung tersync ke Pi5.

---

### Apa yang terjadi kalau lupa pull?

Kalau kamu edit file di rumah **tanpa pull dulu** setelah kerja di kampus, saat push akan muncul error:

```
! [rejected] main -> main (fetch first)
error: failed to push some refs
```

Artinya GitHub punya commit yang belum ada di komputermu. Solusinya:

```bash
git pull origin main   # sync dulu
# kalau ada conflict, selesaikan dulu
git push origin main   # baru push
```

---

## 5. Troubleshooting Umum

### ❌ Error: "Author identity unknown"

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

### ❌ Push ditolak: "fetch first"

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

---

## 6. Referensi Cepat

### Bacaan Wajib — Git Cheat Sheet

Tidak perlu hafal semua perintah git. Simpan salah satu (atau ketiganya) ini di browser kamu:

| Sumber | Link | Kelebihan |
|--------|------|-----------|
| **GitHub** (official) | https://education.github.com/git-cheat-sheet-education.pdf | Satu halaman, bisa diprint, paling banyak dipakai di kampus |
| **Atlassian** | https://www.atlassian.com/git/tutorials/atlassian-git-cheatsheet | Paling lengkap, ada penjelasan konteks tiap perintah |
| **GitLab** | https://about.gitlab.com/images/press/git-cheat-sheet.pdf | Layout bersih, berwarna, enak dibaca |

> Rekomendasi: print yang **GitHub** dan tempel di meja. Kalau butuh penjelasan lebih dalam, buka yang **Atlassian**.

---

### Workflow harian

```bash
# Mulai kerja
git pull origin main

# Selesai kerja
git add .
git commit -m "deskripsi singkat perubahan"
git push origin main
```

### Buat repo baru

```bash
# buat .gitignore dulu, supaya file rahasia tidak ikut
git init
git add .
git status
git commit -m "first commit"
gh repo create nama-repo --public --source=. --push
```

### Perintah `gh` yang berguna

```bash
gh repo list              # lihat semua repo kamu di GitHub
gh repo view --web        # buka repo aktif di browser
gh repo clone nama-repo   # clone repo tanpa copy-paste URL
```

### Cek status

```bash
git status                # lihat file apa yang berubah
git log --oneline -5      # lihat 5 commit terakhir
cat ~/.gitconfig          # lihat konfigurasi git global
```

---

## 7. Tantangan: Pura-pura Punya Dua Komputer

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

---

## 8. Lanjut ke Mana?

Versi videonya ada di playlist [belajar-github](https://www.youtube.com/playlist?list=PLVjcIQtGWufE). Panduan ini paling cocok dengan episode 1 dan 2. Setelah itu, ada proyek yang bisa langsung dicoba:

| Ceritanya | Repo |
|--------|------|
| Lampunya di atas tiang, programnya salah | [Git-OTA](https://github.com/hendrieepis/Git-OTA): update ESP32 lewat Wi-Fi dari GitHub Releases, tanpa kabel USB |
| Lampunya mati tengah malam | [unit-test-esp32](https://github.com/hendrieepis/unit-test-esp32): cek program di laptop, sebelum dipasang |
| Semua uji lolos, penggunanya masih kesal | [data-lapangan-esp32](https://github.com/hendrieepis/data-lapangan-esp32): alat melapor ke Google Sheets |
| Ganti ke ESP32-C6, restart terus | [satu-kode-banyak-esp32](https://github.com/hendrieepis/satu-kode-banyak-esp32): satu program untuk banyak papan |
| Sudah dibetulkan, banjir lagi | [RelayAman](https://github.com/hendrieepis/RelayAman): membuat library sendiri |

Contoh file untuk kompilasi otomatis (episode 6) ada di folder [`contoh/`](contoh).

---

> **Tips terakhir:** Git itu seperti save game. `commit` = save, `push` = upload ke cloud, `pull` = download save terbaru. Biasakan push setiap selesai sesi kerja, dan pull setiap mulai sesi baru — di komputer manapun.
