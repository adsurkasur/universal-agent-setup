# AGENTS.md

Panduan untuk agen AI (Claude Code, Codex, Warp, dll.) yang bekerja di repositori ini.

## Repo ini apa

Skill agen portabel yang seluruhnya berupa Markdown. Artefak runtime-nya adalah `SKILL.md`: agen membaca frontmatter YAML (metadata + allowed tools) lalu prompt penyunting di bawahnya. Tidak ada langkah build dan tidak ada kode yang dijalankan. Repo ini adaptasi bahasa Indonesia dari [humanizer](https://github.com/blader/humanizer) (Siqi Chen / blader), difokuskan untuk penyuntingan naskah skripsi dan karya ilmiah.

## Berkas kunci

- `SKILL.md` — skill-nya sendiri. Frontmatter YAML (`name`, `version`, `description`, `compatibility`, `allowed-tools`) diikuti daftar 33 pola bernomor dengan contoh sebelum/sesudah dalam ragam akademik Indonesia. **Ini sumber kebenaran.**
- `README.md` — untuk manusia: instalasi, pemakaian, tabel ringkas 33 pola, dan riwayat versi.
- `.claude-plugin/plugin.json` — manifes plugin Claude Code (opsional).
- `.claude-plugin/marketplace.json` — entri marketplace satu repo agar `/plugin marketplace add opencraftdev/humanizer` berfungsi.
- `LICENSE` — MIT. Hak cipta asli Siqi Chen **wajib dipertahankan** sesuai ketentuan MIT; baris hak cipta OpenCraft ditambahkan untuk adaptasi ini.

## Kontrak pemeliharaan

`SKILL.md` dan `README.md` harus tetap sinkron. Saat mengubah perilaku atau isi:

- **Pola:** skill saat ini mendefinisikan **33 pola bernomor**. Jika menambah, menghapus, atau menomori ulang, perbarui tabel pola README, judul "33 Pola", dan setiap rujukan silang dalam perubahan yang sama.
- **Versi:** frontmatter `SKILL.md` punya `version:`, `README.md` punya "Riwayat Versi", dan `.claude-plugin/plugin.json` punya `version`. Naikkan bersamaan. (`marketplace.json` sengaja tidak memuat versi agar `plugin.json` tetap jadi sumber metadata paket.)
- **Ragam bahasa:** jaga seluruh contoh dan penjelasan dalam bahasa Indonesia baku (PUEBI), dengan konteks akademik/skripsi. Contoh sebelum/sesudah harus berupa kalimat khas naskah ilmiah, bukan blog atau berita.
- **Integritas:** pertahankan catatan integritas dan aturan larangan sitasi fiktif. Jangan menambahkan perilaku yang mengarang sumber atau mengubah substansi naskah.
- **Perbaikan non-obvious:** jika mengubah prompt untuk menangani kegagalan tertentu (mis. tone yang meleset, sitasi yang keliru), tambahkan catatan singkat ke Riwayat Versi README.

## Menyunting SKILL.md

- Pertahankan frontmatter YAML yang valid (format dan indentasi).
- Prompt di bawah frontmatter adalah produknya. Sunting seperti dokumen instruksi yang cermat, bukan kode.
