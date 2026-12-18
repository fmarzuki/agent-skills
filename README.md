# agent-skills

Kumpulan skill untuk coding agent seperti Claude Code. Setiap folder adalah satu
skill dengan instruksi di `SKILL.md`.

## Daftar skill

| Skill | Kegunaan |
|---|---|
| [hc](hc/SKILL.md) | Menjalankan dan mengatur program atau agent di terminal herdr-core lewat CLI `hc` |
| [herdr](herdr/SKILL.md) | Mengatur Herdr: space, tab, dan pane di herdr-app beserta terminal `hc` (Herdr 2), juga Herdr v1 lewat CLI `herdr` |
| [herdr-multi-device](herdr-multi-device/SKILL.md) | Mendelegasikan tugas development ke agent di mesin lain lewat Herdr, lalu memantau, me-review, dan mengambil hasilnya |

## Pemasangan

Clone repo ini, lalu buat symlink skill yang diinginkan ke folder skill Claude Code:

```sh
git clone https://github.com/fmarzuki/agent-skills.git
cd agent-skills
mkdir -p ~/.claude/skills
for skill in hc herdr herdr-multi-device; do
  ln -s "$PWD/$skill" ~/.claude/skills/
done
```

Dengan symlink, `git pull` sekaligus memperbarui skill yang terpasang. Kalau
folder skill dengan nama yang sama sudah ada di `~/.claude/skills`, pindahkan
dulu sebelum membuat symlink.

## herdr-multi-device

Mesin tempat Anda bekerja menjadi orkestrator, mesin lain menjadi pekerja. Setiap
agent mendapat worktree dan branch sendiri. Hasilnya diambil lewat Git melalui
SSH, dan merge tetap menunggu keputusan Anda.

Yang dibutuhkan:

- herdr-core (`hc`), dengan agent orkestrator berjalan di dalam terminalnya
  (`$HC_TERMINAL_ID` terisi)
- mesin pekerja berstatus `connected` di `hc machine ls`
- akses SSH dari orkestrator ke mesin pekerja
- repo yang sama di kedua mesin, dan coding agent di mesin pekerja

Contoh permintaan, dengan `worker` sebagai nama mesin di `hc machine ls`:

```text
Kerjakan perbaikan login di mesin worker, lalu review hasilnya.
```

Detail mesin, seperti host SSH, letak repo, dan path agent, bisa dicatat di
`~/.config/herdr-multi-device/machines.md`. Simpan berkas itu di luar repo ini.
Kalau belum ada, agent akan mencari detailnya dan menawarkan untuk menyimpannya.
