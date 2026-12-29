# 4. Kerja di Banyak Komputer

Ini skenario yang sangat umum, dan kalau belum tahu caranya bisa bikin frustrasi.

Misalnya kamu mulai project di **Pi rumah**, sudah lumayan jauh progressnya. Besok berangkat kampus, mau lanjut kerja di sana. Bagaimana caranya supaya kerjaan di rumah bisa dilanjut di kampus — tanpa copy-paste lewat flashdisk atau kirim file lewat WhatsApp?

Jawabannya: **push dulu sebelum pergi, pull dulu sebelum mulai**.

## Pola dasar — wajib diingat

```
Mau mulai kerja  →  git pull
Selesai kerja    →  git add . && git commit -m "pesan" && git push
```

## Skenario lengkap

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

Alamat `git@github.com:...` ini memakai SSH key, jadi komputer kampus juga harus sudah punya SSH key sendiri (lihat [bagian 2](ssh.md)). Kalau waktu `gh auth login` kamu memilih HTTPS, pakai alamat `https://github.com/usernamekamu/nama-repo.git`.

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

## Apa yang terjadi kalau lupa pull?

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
