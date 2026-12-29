# 3. Buat Repo Baru — Dari VSCode sampai Nemu `gh`

## Awalnya: cara resmi dari GitHub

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

## Ketemu jalan pintas pertama: VSCode

Sampai ketemu solusi yang lebih praktis: **VSCode**. Setelah `git init`, `git add .`, `git commit`, tinggal jalankan:

```bash
code .
```

Masuk VSCode, klik icon Source Control (icon bercabang di sidebar kiri), lalu klik **Publish to GitHub**. Nanti muncul pilihan nama repo (biasanya diambil otomatis dari nama folder) dan opsi public atau private. Klik, selesai — repo langsung terbuat dan ter-push.

Lumayan praktis. Tidak perlu buka browser, tidak perlu copy-paste URL.

---

## Tapi ternyata masih ada yang lebih simpel: `gh`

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
Pilih `SSH` kalau kamu sudah punya SSH key (disarankan, lihat [bagian 2](ssh.md)). Kalau belum yakin, pilih `HTTPS` saja dulu, aman.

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
>
>     `--push` enabled but no commits found
>
> Selalu pastikan sudah `git commit` dulu sebelum `gh repo create`.

> ⚠️ **`gh auth login` harus dilakukan di tiap komputer baru**
> Sama seperti `git config --global`, login `gh` tidak otomatis tersync ke komputer lain. Kalau lupa login dan langsung jalankan `gh repo create`, akan muncul:
>
>     HTTP 401: Requires authentication
>     Try authenticating with:  gh auth login
>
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
