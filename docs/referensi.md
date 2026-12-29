# 6. Referensi Cepat

## Bacaan Wajib — Git Cheat Sheet

Tidak perlu hafal semua perintah git. Simpan salah satu (atau ketiganya) ini di browser kamu:

| Sumber | Link | Kelebihan |
|--------|------|-----------|
| **GitHub** (official) | https://education.github.com/git-cheat-sheet-education.pdf | Satu halaman, bisa diprint, paling banyak dipakai di kampus |
| **Atlassian** | https://www.atlassian.com/git/tutorials/atlassian-git-cheatsheet | Paling lengkap, ada penjelasan konteks tiap perintah |
| **GitLab** | https://about.gitlab.com/images/press/git-cheat-sheet.pdf | Layout bersih, berwarna, enak dibaca |

> Rekomendasi: print yang **GitHub** dan tempel di meja. Kalau butuh penjelasan lebih dalam, buka yang **Atlassian**.

---

## Workflow harian

```bash
# Mulai kerja
git pull origin main

# Selesai kerja
git add .
git commit -m "deskripsi singkat perubahan"
git push origin main
```

## Buat repo baru

```bash
# buat .gitignore dulu, supaya file rahasia tidak ikut
git init
git add .
git status
git commit -m "first commit"
gh repo create nama-repo --public --source=. --push
```

## Perintah `gh` yang berguna

```bash
gh repo list              # lihat semua repo kamu di GitHub
gh repo view --web        # buka repo aktif di browser
gh repo clone nama-repo   # clone repo tanpa copy-paste URL
```

## Cek status

```bash
git status                # lihat file apa yang berubah
git log --oneline -5      # lihat 5 commit terakhir
cat ~/.gitconfig          # lihat konfigurasi git global
```
