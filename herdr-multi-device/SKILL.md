---
name: herdr-multi-device
description: "Orkestrasi beberapa coding agent di beberapa mesin lewat herdr-core `hc --on <mesin>`: mesin ini menjadi orkestrator, mesin lain menjadi pekerja. Bagi tugas, buat worktree per agent, jalankan, pantau, review, dan ambil hasilnya. Use when the user asks to delegate development work to an agent on another machine, mentions multi agent / multi device, names a machine listed in `hc machine ls` as the place to do the work, or wants parallel agents across machines, and $HC_TERMINAL_ID is set. For agents on this machine only use the hc skill; for panes, tabs and spaces use herdr-app."
---

# Multi-agent, multi-device dengan Herdr

Anda orkestrator di mesin ini. Pekerja adalah agent di mesin lain, dijalankan
lewat `hc`. Muat konteksnya dulu:

```sh
hc --skill        # manual; kalau berbeda dengan skill ini, manual yang benar
hc machine ls     # nama mesin, state harus "connected", versi hc
cat ~/.config/herdr-multi-device/machines.md   # detail mesin milik pengguna, kalau ada
```

## Detail mesin

`machines.md` mencatat, untuk tiap mesin: nama di `hc`, host SSH, letak repo,
path absolut agent, model yang dipakai, dan batasan khusus. Berkas itu sengaja
di luar folder skill: jangan salin isinya ke skill atau repo.

Kalau berkasnya tidak ada, cari sendiri lalu tawarkan untuk menyimpannya:

```sh
hc exec --on worker bash -lic 'command -v claude codex opencode; echo "$HOME"; id -nG'
```

Contoh di bawah memakai nilai pengganti. Ganti dengan nilai sebenarnya:

| Pengganti | Arti |
|---|---|
| `worker` | nama mesin pekerja di `hc machine ls` |
| `worker-ssh` | host SSH mesin itu (bisa sama dengan namanya di `hc`) |
| `/home/dev/projects/app` | repo di mesin pekerja |
| `~/projects/app` | repo yang sama di orkestrator |
| `/home/dev/.local/bin/claude` | path absolut agent di mesin pekerja |
| `worker/t16` | alamat terminal yang dikembalikan `hc run` |

## Kapan dipakai

Delegasikan kalau tugasnya bisa berdiri sendiri: cakupan berkas jelas dan ada
cara membuktikan selesai. Tugas kecil kerjakan sendiri. Mulai dengan 1 pekerja,
paling banyak 2 kecuali pengguna meminta lebih. Dua pekerja tidak boleh mengubah
berkas yang sama.

## Batas keras

- Pekerja tidak push, merge, deploy, atau ssh ke mesin lain, dan tidak
  menjalankan agent lain. Tulis larangan ini di setiap prompt tugas.
- Larangan di prompt bukan pengaman: agent bisa memakai semua akses milik akun
  OS-nya, termasuk kunci SSH dan Docker. Jangan memakai `bypassPermissions` /
  `--dangerously-skip-permissions` di mesin pekerja.
- Orkestrator juga hanya push, merge ke branch utama, atau deploy kalau pengguna
  memintanya.
- Jangan kirim secret lewat prompt, `hc send`, atau argumen perintah. URL remote
  Git bisa memuat token: `git remote -v | sed -E 's#://[^@]*@#://<REDACTED>@#'`.
- Agent di mesin lain bisa memakai model atau penyedia yang berbeda. Periksa di
  layar awalnya, dan beri tahu pengguna sebelum kode dikirim ke penyedia lain.
- Di akun OS yang dipakai bersama, sesi agent bisa dibaca orang lain.
- `hc ls` menampilkan terminal pengguna di semua mesin. Kirim input, kill, atau
  rm hanya pada terminal yang Anda jalankan sendiri.

## Alur

Contoh: tugas `fix-login`, branch dasar `main`.

### 1. Periksa titik awal

```sh
hc exec --on worker --cwd /home/dev/projects/app git status -sb
hc exec --on worker --cwd /home/dev/projects/app git rev-parse main
git -C ~/projects/app rev-parse main
```

Commit harus sama. Kalau berbeda, atau ada perubahan yang belum di-commit dan
dibutuhkan tugas ini, tanyakan pengguna. Jangan stash, reset, atau pull sendiri.

### 2. Buat worktree

```sh
hc exec --on worker --cwd /home/dev/projects/app \
  git worktree add ../app-fix-login -b agent/fix-login main
```

Satu agent = satu worktree = satu branch `agent/<tugas>`. Worktree baru tidak
berisi berkas yang di-ignore Git, seperti `.env`, `vendor/`, atau
`node_modules/`. Port, nama project compose, dan database tetap dipakai bersama:
bedakan kalau menjalankan stack, dan jangan jalankan migrasi atau test yang
menghapus data pada database yang dipakai stack lain.

### 3. Jalankan pekerja

```sh
hc run --bg --on worker --name fix-login \
  --cwd /home/dev/projects/app-fix-login \
  /home/dev/.local/bin/claude --permission-mode acceptEdits "<tugas>"
```

Pakai **path absolut** ke agent: PATH di mesin pekerja bisa tidak memuatnya, dan
nama saja gagal dengan `spawn_failed`. Catat `address` dari output dan pakai
alamat itu seterusnya. Pekerja berhenti kalau terminal Anda berakhir; untuk
tugas panjang tambahkan `--outlive-parent`.

Isi tugas:

```text
Tujuan: <satu hasil yang jelas>
Konteks: <berkas, gejala, keputusan yang sudah diambil>
Boleh diubah: <berkas/direktori>
Bukti selesai: <perintah test dan hasil yang diharapkan>
Larangan: jangan push, merge, deploy, ssh ke mesin lain, atau menjalankan agent lain.
Akhiri: commit di branch ini, lalu tulis ringkasan, hasil test apa adanya, dan
hal yang belum selesai. Kalau buntu, berhenti dan jelaskan.
```

Pekerja tidak melihat percakapan Anda; semua yang ia perlukan harus ada di tugas.

### 4. Pantau

```sh
hc wait worker/t16              # satu wait per tool call, jangan sleep/poll
hc get worker/t16               # status dan turn
hc read --lines 100 worker/t16
hc send worker/t16 "Tambahkan test untuk kasus Y"
```

| Hasil | Tindakan |
|---|---|
| `done` | Lanjut ke review. Ini berarti gilirannya selesai, bukan tugasnya benar |
| `blocked`, "trust this folder" | Biasa terjadi di folder baru. Menyetujui berarti memercayai **seluruh repo**: minta izin pengguna, lalu baca layar dan pilih Yes (`hc keys <t> down enter` kalau kursor di No) |
| `blocked`, izin perintah | Baca layar, teruskan ke pengguna. Jangan pakai `send --force` |
| `status: null`, `turn: 0` | Masih memulai; `hc wait` lagi |
| `timeout` | Bukan gagal; `hc wait` lagi |
| `error` / exit | `hc read`, cari sebabnya, jangan langsung jalankan ulang |

Andalkan `hc wait` dari sisi Anda, bukan laporan `hc send` dari pekerja: `hc`
bisa tidak ada di PATH shell mesin pekerja.

Untuk beberapa pekerja: `hc wait --children any`, atau `all` kalau butuh semuanya.

### 5. Review dan ambil hasil

Ambil branch langsung lewat SSH, tanpa push ke remote Git:

```sh
cd ~/projects/app
git fetch worker-ssh:/home/dev/projects/app agent/fix-login:review/fix-login
git log --oneline main..review/fix-login
git diff main...review/fix-login
```

Baca diff-nya sendiri dan jalankan ulang test; laporan pekerja bukan bukti.
Perlu perbaikan: `hc send` ke pekerja yang sama, lalu fetch lagi. Pindahkan kode
hanya lewat Git, jangan rsync dua arah.

Laporkan ke pengguna: apa yang berubah, test apa yang Anda jalankan beserta
hasilnya, yang belum selesai, dan nama branch. Merge menunggu keputusan pengguna.

### 6. Bersihkan

Setelah hasil diterima dan commit-nya sudah ada di orkestrator:

```sh
hc kill worker/t16; hc rm worker/t16
hc exec --on worker --cwd /home/dev/projects/app git worktree remove ../app-fix-login
```

Kalau `worktree remove` menolak karena ada perubahan, lihat isinya dulu; jangan
langsung `--force`. Hapus branch `agent/*` hanya kalau pengguna setuju.

## Menampilkan ke pengguna

Hanya kalau diminta (lihat skill `herdr-app`):

```sh
herdr-app do space.new --name app-worker --machine worker --folder /home/dev/projects/app
```
