# agent-skills-character-design

Desain karakter & maskot konsisten untuk animasi/video.

Kumpulan 6 skill untuk AI agent (Muse, Claude Code, dan agent lain yang membaca format `SKILL.md`). Setiap skill ada di folder `skills/<nama-skill>/` dengan `SKILL.md` sebagai pintu masuknya, plus file pendukung (referensi, script, template) bila ada.

## Cara pakai di agent lain

1. Clone repo ini, atau ambil folder skill yang dibutuhkan saja dari `skills/`.
2. Salin folder skill ke direktori skill agent kamu (mis. `~/.claude/skills/` untuk Claude Code, atau folder custom-skills agent kamu).
3. Agent membaca `name` + `description` di frontmatter `SKILL.md` untuk memutuskan kapan skill dipakai; isi lengkapnya dibaca saat skill terpicu.
4. Skill yang menyebut tool/library eksternal (mis. Blender, ffmpeg, Remotion) butuh tool itu terinstall terpisah; cara install per proyek dicatat di dalam skill-nya, tidak ada script instalasi yang dijalankan otomatis dari repo ini.

## Daftar skill (6)

| Skill | Deskripsi |
|---|---|
| [character-passport](skills/character-passport/SKILL.md) | >- |
| [horror-style](skills/horror-style/SKILL.md) | Psychological horror art direction for Blender assets inspired by Silent Hill, Resident Evil, Chilla's Art, Fear to Fathom, and Iron Lung. Use for sparse indust |
| [varg-character-design](skills/varg-character-design/SKILL.md) | >- |
| [varg-video-formats](skills/varg-video-formats/SKILL.md) | Paket format video Varg: birthday, occasion, music video, podcast, mockups, video editing, edit library, publish skill sebagai bab referensi. |
| [varg-video-prompting](skills/varg-video-prompting/SKILL.md) | >- |
| [visual-styles](skills/visual-styles/SKILL.md) | Paket gaya visual: anime, cartoon, chibi, comic, manga, pixel art, retro, vector, painterly, noir, minimalist, dan gaya visual lain sebagai bab referensi. Pakai |

## Atribusi & lisensi

Sebagian skill di repo ini adalah ringkasan pola pemakaian yang ditulis ulang dari repo/dokumentasi pihak ketiga, bukan salinan mentah. Sumber dan lisensi aslinya dicantumkan di [ATTRIBUTION.md](ATTRIBUTION.md) dan di dalam `SKILL.md` masing-masing; hak cipta tetap milik pemilik aslinya. Skill tanpa atribusi pihak ketiga boleh dipakai bebas dengan atribusi ke repo ini. Periksa lisensi asal sebelum pemakaian komersial, terutama skill berlisensi GPL/AGPL dan yang lisensinya source-available.

Bagian dari seri repo klaster skill: lihat indeks di repo `agent-skills-index`.
