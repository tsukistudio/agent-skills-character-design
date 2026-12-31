# Craft evidence detail: voice, props and sheets

Speech-rate numbers, voice rules and template, prop material/wear values and passport template, sheet conventions and pack template, sources, verbatim quotes and the ten best sources behind sections 4-6 of `craft-evidence.md`. Open when setting a voice line, a prop passport, or a sheet pack.

Compiled 2026-11-03 from opened sources; WebFetch quotes may drift slightly, PDF quotes are exact. **unverified** = not confirmed on an opened page; **(derived)** = synthesis, not one source's claim. Each section: numbered checkable rules, template, sources with URL + quote.

---

## 4. How they speak

### Numbers to use

| Speech style | Words per minute | Source |
|---|---|---|
| US conversational (classic benchmark) | ~150 | NCVS as quoted by VirtualSpeech (NCVS page itself 404, original **unverified**) |
| Phone conversation, all words / total time (incl. pauses, overlap) | 196 avg, range 111 to 291 | Yuan, Liberman, Cieri 2006 |
| Same, excluding silences ("net" rate) | 236 avg, 158 to 312 | Yuan et al. 2006 |
| Turn-wise rate | 164 | Yuan et al. 2006 |
| BBC radio news bulletins | 168 | Wikipedia "Speech tempo" |
| Spanish RNE bulletins | 210 | Wikipedia "Speech tempo" |
| Audiobooks | 150 to 160 | VirtualSpeech (ACX "155" claims: search snippets only, **unverified**) |
| Radio hosts, podcasters | 150 to 160 | VirtualSpeech |
| Auctioneers | ~250 | VirtualSpeech |
| Sports commentators | 250 to 400 | VirtualSpeech |
| Syllables | ~4 syl/s typical English, 3.3 to 5.9 | Wikipedia "Speech tempo" |

Other facts: older speakers are slower; men slightly faster than women (about 2%); people talk slower and in longer turns with strangers (Yuan et al.). Pauses: brief < 200 ms, medium 200 to 1000 ms, long > 1000 ms, long ones "occurring only in spontaneous speech" (Campione & Véronis). Fundamental frequency: adult men 90 to 155 Hz, adult women 165 to 255 Hz (Wikipedia, Baken 2000).

### Rules (checkable)
1. **Budget words by clip length.** 150 wpm = 2.5 words per second. Max words = seconds x 2.5 (calm) or x 3 (brisk, ~180 wpm). An 8 s Veo clip fits about 20 words calm. Check: count words in the line before generating. **(derived arithmetic)**
2. **Write the pause plan.** Mark brief pauses with commas, medium with full stops or ellipses, and use a long pause (> 1 s) only when the character is thinking spontaneously. ElevenLabs: "Ellipses (...) convey pauses and emphasis"; v3/v4 do not support SSML break tags.
3. **Speed setting range.** ElevenLabs speed 0.7 to 1.2 on models that have it; "Style and Speed sliders are not available in Eleven v4", so control pace with text (punctuation, line length, tags).
4. **Specify accent as region + class/education + first language + strength.** Example: "native English, working-class Glasgow, thick" or "first language Brazilian Portuguese, São Paulo, university-educated, light accent in English". ElevenLabs advises "thick" rather than "strong" and avoiding "foreign" or "exotic". Pull a real reference from IDEA (search by age, gender, ethnicity, location, occupation) or the Speech Accent Archive (everyone reads the same paragraph, so accents compare like for like).
5. **Pitch and timbre in plain words plus a number.** "Low for a man (about 100 Hz), gravelly, slightly creaky at phrase ends." Creaky voice was rated lower on personality traits and linked with "boredom and sadness"; breathy had a small negative effect; smiling voice was rated most positive (Pearsell & Pape). Use creak and breath on purpose.
6. **One verbal habit, rooted in who they are.** A preferred word or phrase, a sentence shape (fragments vs formal), swearing or never swearing (Final Draft). Do not lean on quirks: "the real reason all their characters sound the same is that they haven't yet figured out who each character really is" (filmmaking.net). Every line must do something: "All talk responds to a need, engages a purpose and performs an action" (McKee, quoted by Lamb).
7. **Cover-the-names test.** Remove speaker names from the script; you must still know who says each line (Miyamoto, MovieMaker).
8. **Emotion via audio tags, compatible only.** v3/v4 tags: [laughs], [whispers], [sighs], [exhales], [sarcastic], [curious], [excited], [crying], [snorts], [mischievously], [clears throat], [shouts], [gasps], [strong X accent]. Pair compatible tags; conflicting pairs like [whispers] [excited] are unstable (ElevenLabs blog, search-snippet wording; the v3 prompting doc says tags work best when "the delivery is already in the voice's training data").
9. **Keep one voice consistent across lines:** same voice_id (not a voice name), same model id (e.g. eleven_v4), same stability and similarity (start 0.5 / 0.75, style 0), fixed seed (best effort only), and pass previous_text / next_text or previous_request_ids when splitting a long read. ElevenLabs: "the AI is non-deterministic; setting the sliders to specific values won't guarantee the same results every time." On varg, eleven_v4 calls by voice name have returned 404; use raw voice ids.
10. **Voice Design prompt structure.** "Native <Language>. <Gender>, <Age range>. <Quality level>. Persona: <2–5 words>. Emotion: <2–3 adjectives>." Preview text "should complement the voice description, not contradict it"; "Longer preview texts tend to produce more stable and expressive results."
11. **Match video-model dialogue labels to the voice line.** Kling: "[Character, raspy deep voice]" labels per character; Veo: line in quotes after "says:"; Hedra: describe delivery ("speaking in a calm, steady voice").

### Template: voice line (one per character)
```
Voice ID / model:  ________ / eleven_v4   seed: ____   stability 0.50  similarity 0.75  style 0
Pace:     ___ wpm default (calm 140-150 | conversational 150-170 | brisk 180-200)
          = ___ words per 8 s clip ; pauses: brief (<200 ms, comma) within phrases,
          medium (200-1000 ms, full stop/ellipsis) between thoughts, long (>1 s) only when thinking
Pitch:    low / mid / high for their range (men 90-155 Hz, women 165-255 Hz); ~___ Hz
Timbre:   2 words (e.g. warm, gravelly) ; phonation: modal / breathy / creaky (where)
Accent:   first language ___ ; region ___ ; class/education ___ ; strength: light / thick
          reference: IDEA sample ___ or Speech Accent Archive speaker ___
Verbal habit (one): ___ (and why, from character)
Emotional default: ___ ; allowed tags: [ ] [ ] ; never: ___
Voice Design prompt: "Native ___. ___, in their ___s. Excellent audio quality. Persona: ___. Emotion: ___, ___."
```

Example: "Pace 165 wpm, clips brisk, swallows the ends of sentences, brief pauses only. Pitch mid-low (~110 Hz), warm, slight creak on 'yeah'. First language English, Manchester, working-class, thick. Habit: starts answers with 'Thing is,'. Default: amused patience; tags [laughs], [sighs]; never [shouts]."

### Sources
- Yuan, Liberman & Cieri, "Towards an Integrated Understanding of Speaking Rate in Conversation", Interspeech 2006: https://www.ldc.upenn.edu/sites/default/files/interspeech2006-towards-integrated-understanding.pdf
  - Verbatim: "we find an overall average rate of 196 words per minute (WPM). For individual conversations, the rate measured in this way ranges from 111 WPM to 291 WPM. If we use the word alignments to exclude silences, non-speech noises and so on, we find an average 'net' speaking rate of 236 WPM"; "When talking with strangers or discussing certain topics, people tend to use longer turns but slower speech rates. In general older people have a slower speech, and males tend to speak slightly faster than females."
- Wikipedia, Speech tempo: https://en.wikipedia.org/wiki/Speech_tempo — "A typical speaking rate for English is 4 syllables per second"; "average rate of bulletins varied from 168 (English, BBC) to 210 words per minutes (Spanish, RNE)".
- VirtualSpeech, "Average Speaking Rate and Words per Minute": https://virtualspeech.com/blog/average-speaking-rate-words-per-minute — "the average conversation rate for English speakers in the United States is about 150 wpm" (attributed to NCVS); audiobooks 150-160; auctioneers ~250; commentators 250-400.
- Campione & Véronis 2002, "A Large-Scale Multilingual Study of Silent Pause Duration": https://mail.sprosig.org/sp2002/pdf/campione-veronis.pdf — verbatim: "categorization in brief (< 200 ms), medium (200-1000 ms) and long (> 1000 ms) pauses, the latter occurring only in spontaneous speech."
- Wikipedia, Voice frequency: https://en.wikipedia.org/wiki/Voice_frequency — "a fundamental frequency from 90 to 155 Hz" (men), "from 165 to 255 Hz" (women), citing Baken 2000.
- Pearsell & Pape 2022, "The effects of different voice qualities on the perceived personality of a speaker", Frontiers in Communication: https://www.frontiersin.org/articles/10.3389/fcomm.2022.909427 — breathy voice "with a high rate of air flow"; creaky voice "characterized by very low frequencies which can be irregularly timed".
- IDEA: https://www.dialectsarchive.com/ — "created in 1998 as the internet's first archive of primary-source recordings of English-language dialects and accents"; built "to provide actors the real-life models they need for their characters' accents and dialects"; samples with "gender, age, year of birth, ethnicity, location".
- Speech Accent Archive (George Mason University): https://accent.gmu.edu/ — "Native and non-native speakers of English read the same paragraph and are carefully transcribed."
- ElevenLabs Voice Design: https://elevenlabs.io/docs/product-guides/voices/voice-design and https://elevenlabs.io/docs/eleven-creative/voices/voice-design — template quoted in rule 10; accent examples "A middle-aged man with a thick French accent", "A young woman with a slight Southern drawl"; pacing "Deliberate and measured pacing"; "Including these types of phrases can sometimes reduce the accuracy of the prompt" (quality phrases for niche voices).
- ElevenLabs v3/v4 prompting guide: https://elevenlabs.io/docs/best-practices/prompting/eleven-v3 — tag lists; "Punctuation significantly affects delivery in v4"; "Tags land more readily when the delivery is already in the voice's training data"; "Eleven v4 is a net upgrade over Eleven v3".
- ElevenLabs audio tags help: https://elevenlabs.io/docs/help-center/product/core-capabilities/text-to-speech/how-do-audio-tags-work-with-eleven-v3-alpha — "Wrap a short instruction in square brackets and place it in the text where the delivery should change."; "Eleven v4 Turbo (eleven_v4_turbo) also supports audio tags."
- ElevenLabs v4 overview: https://elevenlabs.io/docs/overview/capabilities/text-to-speech/eleven-v4 — "Style and Speed sliders are not available in Eleven v4, and SSML is not supported."
- ElevenLabs TTS settings: https://elevenlabs.io/docs/eleven-creative/playground/text-to-speech — Stability "determines how stable the voice is and the randomness between each generation. Lowering this slider introduces a broader emotional range"; speed 0.7 to 1.2; "the AI is non-deterministic".
- ElevenLabs API, Create speech: https://elevenlabs.io/docs/api-reference/text-to-speech/convert — seed: "our system will make a best effort to sample deterministically"; previous_text "Can be used to improve the speech's continuity when concatenating together multiple generations"; previous_request_ids for "splitting up a large task into multiple requests".
- Ken Miyamoto, MovieMaker: https://www.moviemaker.com/first-draft-seven-ways-to-give-your-characters-fresh-voices/3 — "cover the character names above the dialogue ... you should be able to tell the difference between who is saying what."
- Final Draft blog: https://www.finaldraft.com/blog/how-to-give-your-characters-unique-voices-in-your-screenplays — "Give characters preferred words, phrases, and terminology. One may swear constantly while another may never."; "Don't Depend on Accents or Speech Quirks".
- filmmaking.net: https://filmmaking.net/blog/show_article.asp?id=268 — "What differentiates most character's dialogue is not how they speak...but what they say and the attitude behind it."
- Kristen Lamb on McKee's *Dialogue*: https://www.goodreads.com/author_blog_posts/22013814-talk-is-cheap-harness-the-true-power-of-dialogue — McKee: "All talk responds to a need, engages a purpose and performs an action."
- **Unverified:** NCVS original page (404); ACX 155 wpm; ElevenLabs blog sentence about compatible/conflicting tag pairs (search snippet; blog page not opened).

---

## 5. Props: material, wear, weight, motion, sound

### Rules (checkable)
1. **Every hero prop has an owner, an age and a routine.** "This briefcase is two years old and the character commutes every day" decides its wear (Freund). Check: the passport states age + use frequency.
2. **Material class first: metal or non-metal (dielectric).** Non-metals reflect about 4% at head-on view; raw metals 70 to 100%. Rust, paint and dirt on metal behave as non-metal ("Metal that is oxidized needs to be treated as dielectric"). Check: shiny areas are where bare metal or glossy coatings are, not everywhere.
3. **Roughness tells history.** The roughness map "describes the surface irregularities that cause light diffusion": handled areas polish smooth (shinier) or scuff rough; prompt the finish per zone ("satin anodised body, polished bright on the thumb rest"). **(zone examples derived)**
4. **Real colour values.** Non-metal base colour stays between about 30-50 and 240 sRGB (no pure black or white); use measured values from physicallybased.info (CC0) when describing or building props. Examples (linear RGB): brass 0.910/0.778/0.423; copper 0.932/0.623/0.522; iron 0.530/0.513/0.494; stainless steel 0.669/0.639/0.598; tire rubber 0.023 grey, roughness 0.7; office paper 0.794/0.834/0.884, roughness 0.8; glass IOR 1.52; water IOR 1.333; skin IOR 1.4, roughness 0.5.
5. **Translucency and liquids read through IOR and colour**, not glow: glass 1.52, water 1.33, honey 1.50, coffee 1.34 (physicallybased.info).
6. **Wear map = contact + exposure + time.**
   - Edges and corners most likely to be knocked or scratched (Substance Metal Edge Wear: "areas of your mesh that are most likely to be knocked or scratched").
   - Grime in crevices, edges and flat surfaces (Substance Dirt: "realistic buildup of dirt and grunge in crevices, edges, and flat surfaces").
   - Where hands touch: grip, trigger, buttons, handles, lid edges (polish, paint worn through, oil darkening). **(derived)**
   - Light/UV fading on the side that faces the sun or window; fabrics yellow and weaken (CCI: light "fades colours and weakens fibres"; UV "a major cause of yellowing").
   - Traces of past life: removed stickers leave residue (Savage, via PremiumBeat).
   - Check: each wear mark has a reason written in the passport.
7. **Weather it, then pull back.** "The goal is to dirty a prop too much, and then try to clean it as best as you can." (Savage via PremiumBeat). For AI: ask for the heavy version in a test still, then dial it to the story level.
8. **Scale is stated in mm and shown next to a hand or the character.** Prop sheets "show what they look like from all angles and the scale of the object to the character and environment" (Lemay).
9. **Weight shows in timing.** Heavy things start and stop slowly; loose parts (straps, cables, cloth, hair, liquid) keep moving after the main mass stops and lag when it starts (follow-through, drag). Natural motion follows arcs; mechanical motion can be straight. (Thomas & Johnston via Wikipedia and frankanollie.com.) Prompt the inertia explicitly (Seedance: "Specify the inertia and continuity between preceding and following actions").
10. **Sound: name the material pair and the action.** Foley splits into feet, moves (cloth) and specifics (props). Write prop sound as "material on material + action + space": "steel keys on a glass desk, quick drop, small room". **(template derived)** from Foley categories.
11. **Never-change list and versions.** Lock the identifying features (silhouette, colour, logo position, a specific dent). Productions make multiples at different breakdown levels for continuity (Summers: "30 shirts ... different levels of breakdown"). For AI, keep one approved reference image per state (new, used, damaged) and never mix states inside a scene. **(AI part derived)**
12. **Functional plausibility check.** Strings, buttons, hinges, screws, text and logos must be countable and make sense (Kamali "Dysfunctional Objects", "Text & Logos").

### Template: prop passport
```
PROP ID: P1   Name:                       Owner: A1        Story job (1 line):
State in this video: new / used daily / damaged (reference image per state: ____)
Age: ___ ; use: ___ times per day/week ; how carried/stored: ___
Dimensions (mm): L ___ W ___ H ___ ; weight: ___ g/kg ; scale ref: held in one hand / two hands / sits at A1's hip
Materials (per zone):
  zone | material | metal? | base colour (name + hex/linear) | finish/roughness 0-1 | specular/IOR | translucency
  body | brushed aluminium | yes | 0.916,0.923,0.924 | 0.35 | metal | none
  grip | black rubber      | no  | 0.023 grey         | 0.70 | F0 0.04 | none
Wear map (where + why):
  edges/corners: ___ (knocks)    contact points: ___ (hands)    crevices: ___ (dirt)
  sun side: ___ (fading)         traces: ___ (stickers, repairs, engraving)
Motion: weight feel ___ ; loose parts (strap/cable/liquid/cloth) and how they lag ___ ; arcs vs straight ___
Sound (foley specifics): handled ___ ; set down on ___ ; moving parts ___
Never change: silhouette ___ ; colour ___ ; logo/text position ___ ; signature mark ___
Do not: ___ (e.g. no visible brand logos, no text)
```

### Sources
- Adobe, "The PBR Guide – Part 2": https://www.adobe.com/learn/substance-3d-designer/web/the-pbr-guide-part-2
  - "The F0 for common dielectric materials is typically set to 0.04 (linear) 4% reflective."; "The reflectance value for raw metal is going to be high, in the range of 70-100% specular, which we can map to 180-255 sRGB."; dark values "should not go under 30-50 sRGB", bright values not "higher than 240 sRGB"; "The roughness map describes the surface irregularities that cause light diffusion."; "Metal that is oxidized needs to be treated as dielectric".
- Physically Based database (Anton Palmqvist, CC0): https://physicallybased.info/ and API https://api.physicallybased.info/materials — "A database of physically based values for CG artists"; values in rule 4 read from the API.
- Adobe Substance 3D Painter, Metal Edge Wear: https://experienceleague.adobe.com/en/docs/substance-3d-painter/using/effects/generators/metal-edge-wear — "creates the appearance of damage and wear on areas of your mesh that are most likely to be knocked or scratched."
- Adobe Substance 3D Painter, Dirt: https://experienceleague.adobe.com/en/docs/substance-3d-painter/using/effects/generators/dirt — "adds realistic buildup of dirt and grunge in crevices, edges, and flat surfaces based on curvature, ambient occlusion."
- Canadian Conservation Institute, CCI Notes 13/1 "Textiles and the Environment": https://www.canada.ca/en/conservation-institute/services/conservation-preservation-publications/canadian-conservation-institute-notes/textiles-environment.html — "Light is essential to viewing and appreciating textiles, but it fades colours and weakens fibres."; "The UV radiation in daylight, sunlight, and some electric light sources is a major cause of yellowing and weakening of fibres."
- Ellen Freund, NEA: https://www.arts.gov/stories/magazine/2016/4/making-art-happen/making-character-whole (quotes in section 1 of `craft-evidence-design-slop.md`).
- PremiumBeat, "How to weather and age props" (Adam Savage techniques): https://www.premiumbeat.com/blog/how-to-weather-and-age-props — "The goal is to dirty a prop too much, and then try to clean it as best as you can."; "fuller's earth powder to look like dust"; "adding stickers and removing them, leaving behind the residue". (Secondary; Tested videos not opened.)
- Wikipedia, Foley (sound design): https://en.wikipedia.org/wiki/Foley_(sound_design) — Feet: "This category entails the sound of footsteps."; Moves: "rubbing two pieces of the same material together near the microphone"; Specifics: doors and other effects.
- Frank & Ollie site: https://www.frankanollie.com/PhysicalAnimation.html — follow through: "When the main body of the character stops all other parts continue to catch up to the main mass of the character, such as arms, long hair, clothing, coat tails or a dress."; drag: "When Goofy starts to run, but his head, ears, upper body, and clothes do not keep up with his legs."; timing: "More drawings between poses slow and smooth the action."
- Wikipedia, Twelve basic principles: https://en.wikipedia.org/wiki/Twelve_basic_principles_of_animation — "Most natural action tends to follow an arched trajectory"; timing establishes mood and weight; "An object's volume does not change when squashed or stretched."
- Brian Lemay, "Production Art" (animation layout/design course PDF): https://brianlemay.com/Pages/animationschool/layout/Production%20Art%204/Production%20Art%20part%201.pdf — verbatim: "Prop designers come up with the 'Prop Sheets' that show what the various objects that the characters will physically interact with in their scenes. They show what they look like from all angles and the scale of the object to the character and environment."
- Cynthia Summers (multiples at breakdown levels): see section 1 of `craft-evidence-design-slop.md`.
- **Unverified / not reached:** Weta Workshop on prop aging (Tim Ferriss transcript had nothing usable); Adam Savage primary videos; prop master interviews beyond Freund.

---

## 6. Turnaround and model sheet conventions

### Rules (checkable)
1. **Views:** at minimum front, 3/4 front, side (profile), back; full set adds 3/4 back. "A turn or turnaround must include at least a front view of the character, a rear view, a profile, and a three-quarter view." (Robledo, Clip Studio)
2. **Orthographic, no perspective.** "An orthographic drawing means, without perspective. It has width and height, but no depth." (Lemay) For AI sheets: ask for "orthographic, flat front-on camera, no lens distortion, same scale in every view".
3. **Same scale on one ground line with horizontal guides.** Draw lines across all views at top of head, eyes, chin, shoulders, waist, knees, feet. "align the top of the head, the bottom of the chin, the center of the eyes, the shoulders, the waist, and the feet" (Binus). Check: lay a ruler across; every feature sits on the same line in every view.
4. **Neutral pose for 3D; personality pose for 2D.** 3D shows use T-pose or A-pose: "characters are drawn in what is called a 'T-pose' ... straight-on front view, a straight-on side view, and a straight-on rear view" (Lemay). Epic's MetaHuman pipeline standardises on A-pose (conform reposes meshes "into the standard MetaHuman A-pose"); A-pose is generally preferred for shoulder deformation (practitioner forums, **unverified** as a standard). For AI image-to-video references, use a relaxed A-pose or natural standing pose, arms slightly away from the body so the silhouette of the torso is visible. **(derived)**
5. **Size comparison / line-up sheet** for the whole cast on one ground line, heights marked; include key props at scale. "There will also be a 'size comparison' sheet that shows how big the characters are to each other as well as their environments." (Lemay) Disney's Little Mermaid line-up chart was "created at the studio and used during the animation process to ensure character size consistency." (VE Galleries)
6. **Expression sheet**: the character's key expressions and "mouth positions for dialogue", plus how far they can go "without going 'off model'". (Lemay) For AI: the six expressions of section 3 in `craft-evidence-acting.md`, same lighting and angle, same head size.
7. **Hand sheet**: hands and feet drawn separately; model sheets depict "Hand and foot sketches" and "Basic facial expressions" (Wikipedia). For AI: open hand, fist, grip on the hero prop, pointing, relaxed at side.
8. **Prop sheet**: every prop the character touches, all angles, with scale to the character (Lemay).
9. **Colour keys / colour script**: per-character palette swatches plus a scene-by-scene colour script for mood (Eggleston). Keep the character palette identical across sheets.
10. **Solve design in silhouette, design interiors with shadow shapes, work out 3/4 first** (Valve TF2 model sheet slide).
11. **The sheet is the source of truth.** Model sheets keep characters "on model" (Wikipedia); Pixar's model packets serve as design blueprints (Cooper Hewitt description via search snippet only, **unverified**: page redirected).
12. **AI-specific checks (derived):** same face identity in every view (compare eye spacing, nose shape, hairline); same costume details count (buttons, pockets, wear marks) in every view; back view invented details match the front; no perspective foreshortening between views; plain neutral background; even flat light so no view hides details.

### Template: sheet pack per character
```
1. Turnaround: front | 3/4 front | side | 3/4 back | back ; orthographic ; one ground line ;
   guide lines at head top, eyes, chin, shoulders, waist, knees, feet ; A-pose ; flat light ; grey bg
2. Expression sheet: neutral listening, genuine laugh, suppressed anger, worry, surprise, contempt
   (same head size and angle; 3/4 front; note AUs under each)
3. Hand sheet: relaxed, fist, open palm, pointing, gripping hero prop P1
4. Prop sheet: each prop front/side/top + one in-hand view; mm dimensions; wear map callouts
5. Line-up: whole cast + key props at scale, height lines every 10 cm
6. Colour key: palette swatches (hex) for character and props; scene colour script strip
```

### Sources
- Wikipedia, Model sheet: https://en.wikipedia.org/wiki/Model_sheet — "A model sheet – also called a character board, character sheet, character study, or simply study – is a document used to help standardize the appearance, poses, and gestures of a character in arts such as animation, comics, and video games."
- Julio Robledo, Clip Studio tutorial "Model Sheets for Character Designers": https://www.clipstudio.net/how-to-draw/archives/164740 — turnaround quote in rule 1; "draw the lines where the most important elements should go: the center of the eyes, the chin, the eyebrows, shoulders etc."
- Binus University DKV, "Character Turnarounds: Understanding Form in 2D Space": https://binus.ac.id/bandung/dkv/2025/11/04/character-turnarounds-understanding-form-in-2d-space/ — five views; "Simple horizontal guidelines drawn across the page that connect key features"; T-pose or A-pose.
- Brian Lemay, "Production Art" PDF: https://brianlemay.com/Pages/animationschool/layout/Production%20Art%204/Production%20Art%20part%201.pdf — quotes in rules 2, 4, 5, 6, 8.
- VE Galleries, Little Mermaid character line-up comparative size chart (1989): https://www.vegalleries.com/art/walt-disney/156/the-little-mermaid-1989/the-little-mermaid-character-line-up-comparative-size-chart-1989 — "created at the studio and used during the animation process to ensure character size consistency."
- Charles Merritt Houghton, "Character Comparison Charts": https://cmerritthoughton.substack.com/p/character-comparison-charts-establishing — "Place each character in a neutral stance, lining them up side by side. Use the height of your main character as a reference"; "Animation giants like Pixar and DreamWorks use comparison charts extensively" (studio claim **unverified** beyond this author).
- Epic Games, MetaHuman body conform controls: https://dev.epicgames.com/documentation/en-us/metahuman/body-conform-controls — verbatim: "When enabled, the fitting algorithm assumes the source body mesh is already in a MetaHuman A-pose ... When disabled, the fitting process reposes the mesh into the standard MetaHuman A-pose after joint fitting, ensuring compatibility with MetaHuman animation and retargeting assets".
- Valve TF2 GDC 2008 PDF (section 1 of `craft-evidence-design-slop.md`): model sheet steps.
- Ralph Eggleston, AWN (section 1 of `craft-evidence-design-slop.md`): colour script.

---

## Ten best sources (for the guide's bibliography)
1. Kamali et al. 2024, How to Distinguish AI-Generated Images from Authentic Photographs — https://arxiv.org/abs/2406.08651
2. Seedance 2.0 official prompt guide (BytePlus) — https://docs.byteplus.com/en/docs/modelark/seedance-2-0-prompt-guide
3. Wikipedia FACS (EMFACS table + AU list) — https://en.wikipedia.org/wiki/Facial_Action_Coding_System
4. Tinwell et al. 2011, upper-face animation and the uncanny — https://vbn.aau.dk/ws/files/63140615/Facial_expression_of_emotion_and_perception.pdf
5. Paul Ekman Group emotion pages + smiling blog — https://www.paulekman.com/blog/science-of-smiling/
6. Valve, Stylization with a Purpose (TF2) — https://cdn.fastly.steamstatic.com/apps/valve/2008/GDC2008_StylizationWithAPurpose_TF2.pdf
7. Riot, Game clarity in League of Legends — https://www.leagueoflegends.com/en-us/news/dev/clarity-in-league/
8. Yuan, Liberman, Cieri 2006, speaking rate in conversation — https://www.ldc.upenn.edu/sites/default/files/interspeech2006-towards-integrated-understanding.pdf
9. ElevenLabs Voice Design + v3/v4 prompting + API docs — https://elevenlabs.io/docs/product-guides/voices/voice-design , https://elevenlabs.io/docs/best-practices/prompting/eleven-v3 , https://elevenlabs.io/docs/api-reference/text-to-speech/convert
10. Adobe PBR Guide part 2 + physicallybased.info — https://www.adobe.com/learn/substance-3d-designer/web/the-pbr-guide-part-2 , https://physicallybased.info/
(Close runners-up: Ellen Freund NEA interview; Brian Lemay Production Art PDF; Bavelas 2002 listener gaze; Bentivoglio 1997 blink rates.)