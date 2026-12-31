# agent-skills-character-design

Desain karakter & maskot konsisten untuk animasi/video.

Kumpulan 15 skill untuk AI agent (Muse, Claude Code, dan agent lain yang membaca format `SKILL.md`). Setiap skill ada di folder `skills/<nama-skill>/` dengan `SKILL.md` sebagai pintu masuknya, plus file pendukung (referensi, script, template) bila ada.

## Cara pakai di agent lain

1. Clone repo ini, atau ambil folder skill yang dibutuhkan saja dari `skills/`.
2. Salin folder skill ke direktori skill agent kamu (mis. `~/.claude/skills/` untuk Claude Code, atau folder custom-skills agent kamu).
3. Agent membaca `name` + `description` di frontmatter `SKILL.md` untuk memutuskan kapan skill dipakai; isi lengkapnya dibaca saat skill terpicu.
4. Skill yang menyebut tool/library eksternal (mis. Blender, ffmpeg, Remotion) butuh tool itu terinstall terpisah; cara install per proyek dicatat di dalam skill-nya, tidak ada script instalasi yang dijalankan otomatis dari repo ini.

## Daftar skill (15)

| Skill | Deskripsi |
|---|---|
| [character-archetypes](skills/character-archetypes/SKILL.md) | Character archetype art direction for Blender covering fantasy races, horror creatures, roles (knight, assassin, detective), and body types (mecha, android, chibi, etc.). |
| [character-passport](skills/character-passport/SKILL.md) | Cast an AI video before anything moves: for every character and hero prop, a passport (one paragraph, every visible detail, pasted word for word into every prompt), a turnaround sheet in the moodboard |
| [chibi-style](skills/chibi-style/SKILL.md) | Chibi and SD proportion art direction for Blender characters with oversized heads, simplified anatomy, and cute silhouette rules. |
| [mascot-puppet-horror](skills/mascot-puppet-horror/SKILL.md) | Mascot and puppet horror art direction for Blender with cheerful brand characters made wrong, felt/foam materials, and uncanny performance. |
| [varg-character-absurd](skills/varg-character-absurd/SKILL.md) | Makes absurd AI characters and mascots people share, on varg: hybrids of a food or object, an animal and one human detail (a T-rex made of bread in a beret, a grumpy cactus mail carrier, a nervous she |
| [varg-character-beautiful-woman](skills/varg-character-beautiful-woman/SKILL.md) | Makes very beautiful AI women who look like real models, not plastic dolls, on varg: striking features written one by one, real skin, styling (hair, makeup, outfit) and light that make a photo look li |
| [varg-character-big-guy](skills/varg-character-big-guy/SKILL.md) | Makes big, heavy AI characters people remember, on varg: very large men (and women) whose size is shown with visible cues instead of numbers, dressed so the contrast tells the joke (a 160 kg florist i |
| [varg-character-cartoon](skills/varg-character-cartoon/SKILL.md) | Makes original cartoon characters in famous, instantly recognisable looks on varg: the yellow 1990s family sitcom, the 3D family feature film, hand-painted anime, paper cut-out, adult sci-fi cartoon,  |
| [varg-character-cringe](skills/varg-character-cringe/SKILL.md) | Makes cringe, deadpan, odd-looking AI characters people argue about, on varg: a photoreal, bizarre-but-believable person (strange haircut, wrong suit, absurd shoes) who takes himself completely seriou |
| [varg-character-design](skills/varg-character-design/SKILL.md) | How to make AI characters people remember, on varg: define the character (premise, archetype, contrast), write the details (face, body, age, flaws, one signature detail), dress them (garment by garmen |
| [varg-character-fitness](skills/varg-character-fitness/SKILL.md) | Makes AI fitness characters on varg (coaches, gym creators, athletes, bodybuilders) with real muscle and skin, a locked signature outfit and colour, and catalog-style wording that gets sports bras, le |
| [varg-character-grandma](skills/varg-character-grandma/SKILL.md) | Makes very old AI characters people remember, on varg: grandmas and grandpas (80+) with a contrast between age and behaviour, real wrinkles and age spots, a loud signature outfit and one prop, as a ch |
| [varg-character-keynote](skills/varg-character-keynote/SKILL.md) | Makes a vertical 9:16 "character on stage" video in one varg render: a custom character (Higgsfield Soul) stands at a conference keynote and delivers a one- or two-line hook with a physical punchline, |
| [varg-consistent-characters](skills/varg-consistent-characters/SKILL.md) | Makes multi-scene ad videos on varg in which the same people, outfits and location stay consistent in every shot, built from real actor photos or generated characters: one profile card per actor, an e |
| [varg-mockups](skills/varg-mockups/SKILL.md) | Mock up a video before paying for it: one self-contained HTML board (storyboard board, moodboard, reference board, look test, plan page, contact sheet) with numbered frames, shot specs, prompts, appro |

## Atribusi & lisensi

Sebagian skill di repo ini adalah ringkasan pola pemakaian yang ditulis ulang dari repo/dokumentasi pihak ketiga, bukan salinan mentah. Sumber dan lisensi aslinya dicantumkan di [ATTRIBUTION.md](ATTRIBUTION.md) dan di dalam `SKILL.md` masing-masing; hak cipta tetap milik pemilik aslinya. Skill tanpa atribusi pihak ketiga boleh dipakai bebas dengan atribusi ke repo ini. Periksa lisensi asal sebelum pemakaian komersial, terutama skill berlisensi GPL/AGPL dan yang lisensinya source-available.

Bagian dari seri repo klaster skill: lihat indeks di repo `agent-skills-index`.
