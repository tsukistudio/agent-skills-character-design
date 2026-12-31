# Craft evidence: design, slop tells, acting, voice, props, sheets

Compiled 2026-11-03 from opened sources (WebFetch, or curl + pdftotext for PDFs). WebFetch quotes may drift slightly; PDF quotes are exact. Anything not confirmed on an opened page is marked **unverified** in the detail files; **(derived)** marks synthesis, not a claim any one source makes. This file keeps the checkable rules; full templates, verbatim quotes, URLs and unverified items are in the detail files listed at the end.

## 1. Character design that is not generic

1. **Story and job first, looks last.** Before any image prompt write five lines: job/role, what they carry every day, how long they have owned their main clothes, what they want in this video, what is in their way. Every visible item must trace to one of those lines. (Landis: "we're creating the people in the story"; Carter: "costume design is storytelling"; Freund: a person is "a collection of what they carry and what they wear.")
2. **Silhouette test.** Fill the full-body render flat black on white: a stranger must name the character or at least their role, and no two cast outlines may match. (Valve TF2; Riot: "Silhouettes are the single most important thing for champion recognition.")
3. **One primary feature in the silhouette.** One signature item or shape showing their source of power or job, breaking the outline, never removed or significantly altered in later shots or outfits (Riot).
4. **Shape language on purpose.** Dominant shape (round = approachable, square = sturdy, triangle = sharp/dangerous) plus a secondary shape for contrast; mixing can mislead. You must be able to name the dominant shape and say why.
5. **Detail hierarchy: big, medium, small.** Detail only where the eye should go (face, hands, signature item), rest areas plain; squinting, detail clusters in 1-3 places. "Having detail everywhere is as good as having no detail at all" (Teguh). Highest value contrast where the action is, gradient dark feet to light chest (TF2).
6. **Proportions in numbers.** Height in cm, head-heights, eye line. Higher eyes relative to nose and mouth read older; bigger eyes read younger and more exaggerated (Teguh).
7. **No twins.** Left and right must not mirror in pose, face or costume; at least two deliberate asymmetries (parting, scar, one rolled sleeve, bag on one side, uneven wear).
8. **One flaw, one signature detail (derived).** One real imperfection (chipped tooth, uneven brows, nose bump, acne scars, freckles, glasses marks) and one personal object with a story. A flaw moves the face away from the AI average (section 2).
9. **Costume logic: clothes are history.** Per garment: when bought, how often worn, what work it has done, how it is cared for. Wear goes where the body acts on cloth: "Where do they lean? Where do they sweat?" A daily-commute briefcase is rubbed on the floor; one bought last week and guarded has almost no aging (Freund). New vs old is a story choice.
10. **Wear map (derived).** Elbows, knees, seat, cuffs, collar edge, hem, pocket mouths, bag-strap shoulder, shoe toe and heel; sweat at collar and underarms; fading on sun-facing surfaces; dirt in seams and creases. At least three explainable wear marks in a medium shot.
11. **Layering and function fit the world** and the job, not fashion defaults (Summers: "Layering is essential"; Carter's protective layers for Shuri's lab).
12. **Fixed palette, colour script for change.** Lock 3-5 swatches per character (skin, hair, main garment, accent, signature item) as hex + name. Colour changes only along a written colour script, not shot by shot (Eggleston). Team or role can be colour-coded.
13. **Interior shapes echo the silhouette**: folds, seams and shadow shapes repeat the outline's main shape (TF2).
14. **Stop when it reads.** Work out the 3/4 view first, in silhouette; "Doodling with detail will cause you to lose that first impression" (Stanchfield).

Character-card template: `craft-evidence-design-slop.md`.

## 2. What makes AI characters look like slop

Generated faces drift to the statistical middle: more average, symmetric, attractive, younger, lighter-skinned, and people mistake these average faces for real ones (AI hyperrealism) — averageness is a sameness problem, not a realism win. Diffusion images add waxy skin, glossy eyes, over-soft windswept hair, a "cinematic" look, glitchy clothing and objects that do not work.

Yes/no checks on a frame or clip:

- **Face and body:** waxy/shiny/plastic skin with no pores; glossy or hollow eyes, misaligned or non-round pupils, empty gaze; hair too soft and windswept while the frame is still, or at a different resolution; an average symmetric attractive face that could be anyone; the demographic default (young, light-skinned, slim — Dinkar et al. found 86.5% lighter skin tones and 74% younger age ratings; stereotypes persist whether or not prompts mention identity, Bianchi et al.; women younger and smiling more, men older and more neutral/angry, Zhou et al.); the same lips-only smile (AU12 without cheek raise AU6) that drops off abruptly; teeth with unlikely alignment or count; hands with extra/missing fingers or a detached thumb; a frozen upper face while talking, which "exaggerates the uncanny", significantly for fear, sadness, disgust and surprise (Tinwell et al.).
- **Wardrobe and props:** clothes straight off the rack with no creases, fading, lint or pocket stretch (derived); glitched details (atypical stitching, crooked plaid, a strap merging into the shirt, odd buckles); factory-new props the story says are used daily (derived, Freund's briefcase rule); dysfunctional objects (wrong string counts, impossible mechanisms); fake glyph-like text and logos.
- **Scene and style:** over-cinematic dramatic light for an ordinary moment; detail or resolution mismatch between subjects; sociocultural or historical implausibility.

Counter-rules (derived): replace beauty words ("beautiful", "flawless", "perfect skin", "8K", "cinematic") with observable features ("visible pores on the nose, faint acne scars, slightly crooked lower teeth, uneven eyebrows, flyaway hairs"); state age, skin tone, body type and an ordinary job explicitly (counter-prompting only partly mitigates defaults); ask for ordinary light matching the location unless the story needs drama; name wear ("collar slightly frayed, elbows shiny, faded shoulders"); approve stills before video and run this checklist on the still.

## 3. Acting and emotion that read as real

1. **Objective, obstacle, action** in every shot: "wants ___, but ___, so she ___" (Hagen's questions; Hooks).
2. **Thought before emotion, emotion before action.** Cue, character notices (eyes move first), thought lands (pause), face changes, body acts. "Thinking tends to lead to conclusions, and emotion tends to lead to action" (Hooks).
3. **One action verb per beat**, played until a new cue changes it.
4. **Acting is reacting.** Write the listener's reaction as carefully as the speaker's line; lines come only after something prompted them (Meisner: "living truthfully under imaginary circumstances").
5. **Given circumstances** in the prompt: who, where, what time, what just happened (Hagen).
6. **Physical behaviour, never abstract emotion words alone.** Seedance 2.0: "Use specific physical details to express emotions, replacing abstract words such as 'very sad'"; Runway: clear, observable descriptions instead of abstract concepts.
7. **Upper face moves while talking.** Name a brow or lid action in every speaking shot (Tinwell; brows as "batons" for emphasis).
8. **Small, slow, continuous movements** beat big ones; avoid high-burst large actions (Seedance). "Yelling is a weak acting choice" (Hooks). Restrain gestures in the prompt (Hedra).
9. **Timing tells.** Genuine expressions have smooth onset and offset; a smile that drops off too abruptly reads false. Surprise is "the briefest of all the emotions, lasting a few seconds at most" (Ekman). Asymmetry, apex duration and other actions predict genuineness better than AU6 alone; judge emotion on motion, not stills (Krumhuber & Manstead).
10. **Eyes.** Blinks about 17/min at rest, 26/min in conversation, 4.5/min reading (Bentivoglio et al.). Thinking raises gaze aversion and helps performance. Listeners look at speakers far more than the reverse (75% vs 40% in one study). Speakers look up at key points and listeners answer "mhm" or a nod in that gaze window (Bavelas et al.).
11. **Breath is part of the emotion**: respiration tracks calm-excitement and relaxation-tenseness; sighs "both express and induce relief from stress".
12. **Micro-expressions** typically last under 1/2 second; use them for leaks of a hidden feeling, not the main performance.

FACS prototypes (EMFACS): Happiness 6+12; Sadness 1+4+15; Surprise 1+2+5B+26; Fear 1+2+4+5+7+20+26; Anger 4+5+7+23; Disgust 9+15+17; Contempt R12A+R14A (right side only). Duchenne smile = AU6 + AU12; the Pan-Am smile is zygomatic major alone. AU6 is needed for a good screen smile but not proof of a felt one — timing and symmetry matter too. Full AU names and intensities: `craft-evidence-acting.md`.

The six expressions for video — neutral listening, genuine laugh, suppressed anger, worry, surprise, contempt/smug — cover dialogue's real needs and where models fail: listening is most of a two-person scene, laugh tests the Pan-Am tell, suppressed anger stops shouting, worry depends on the inner brows Tinwell shows getting lost, surprise must stay brief, and contempt is the only unilateral expression so it tests symmetry bias. Per-expression cause, brow/eyes/mouth/head/hands/breath tells and prompt phrases: `craft-evidence-acting.md`.

Video-model failure checks: mouth-only emotion (freeze three speech frames; brows or lids must differ); Pan-Am smile or smile snapping off; over-acting and big gestures; expressions held for the whole 5-8 s clip; symmetric contempt; smiling mouth with blank eyes or gaze to nowhere; no blinking or perfectly rhythmic blinking (the rhythmic tell is vendor-blog, unverified); frozen listener with no nods; abstract prompts ("she is sad"); demographic drift when emotion is requested (angry/sad shifts faces older and male — lock identity with reference images).

Model-guide wording that works: Veo 3.1 formula [Cinematography] + [Subject] + [Action] + [Context] + [Style & Ambiance], dialogue in quotes, reference "ingredients" for consistency; Kling 3.0 unique consistent character labels (no pronouns/synonyms), action described before dialogue, voice labels like "[Character, raspy deep voice]"; Seedance 2.0 body-part-specific actions with range/speed/force and stated inertia; Runway positive, concrete, non-conflicting phrasing; Hedra describe the delivery, clean audio, restrain gestures, approved-angle library; OmniHuman 1.5 sequence [Camera] + [Emotion] + [Speaking state] + [Specific actions], explicit verbs like "listening quietly". Exact quotes and example emotion lines: `craft-evidence-acting.md`. Performance-line template: `craft-evidence-acting.md`.

## 4. How they speak

Key numbers: conversational English about 150 wpm (classic benchmark, original unverified); measured phone conversation 196 wpm including pauses, 236 net excluding silences, 164 turn-wise (Yuan, Liberman & Cieri 2006); BBC news bulletins 168, Spanish RNE 210; audiobooks and podcasters 150-160. Older speakers slower, men about 2% faster, slower and longer turns with strangers. Pauses: brief under 200 ms, medium 200-1000 ms, long over 1000 ms (long ones only in spontaneous speech). Fundamental frequency: men 90-155 Hz, women 165-255 Hz. Full table: `craft-evidence-voice-props-sheets.md`.

1. **Budget words by clip length (derived).** 150 wpm = 2.5 words/second; max words = seconds x 2.5 calm or x 3 brisk. An 8 s clip fits about 20 words calm. Count before generating.
2. **Write the pause plan**: commas for brief, full stops or ellipses for medium, a long pause only for spontaneous thinking. ElevenLabs ellipses convey pauses and emphasis; v3/v4 do not support SSML break tags.
3. **Pace control.** ElevenLabs speed 0.7-1.2 where available; "Style and Speed sliders are not available in Eleven v4", so control pace with punctuation, line length and tags.
4. **Accent as region + class/education + first language + strength** ("native English, working-class Glasgow, thick"). ElevenLabs advises "thick" over "strong" and avoiding "foreign"/"exotic". Pull a real reference from IDEA (searchable by age, gender, ethnicity, location, occupation) or the Speech Accent Archive (same paragraph for everyone).
5. **Pitch and timbre in plain words plus a number** ("low for a man, about 100 Hz, gravelly, slightly creaky at phrase ends"). Creaky voice rated lower and linked with boredom/sadness, breathy slightly negative, smiling voice most positive — use creak and breath on purpose.
6. **One verbal habit rooted in who they are** (preferred phrase, sentence shape, swearing or never). Quirks do not fix sameness: characters sound alike when who they are is undecided. Every line performs an action (McKee).
7. **Cover-the-names test**: with speaker names removed, you must still know who says each line.
8. **Audio tags, compatible only** (v3/v4: [laughs], [whispers], [sighs], [exhales], [sarcastic], [curious], [excited], [crying], [snorts], [mischievously], [clears throat], [shouts], [gasps], [strong X accent]). Conflicting pairs like [whispers] [excited] are unstable; tags land best when the delivery is already in the voice's training data.
9. **One voice consistent across lines**: same voice_id (not a name — on varg, eleven_v4 calls by voice name returned 404), same model, stability/similarity (start 0.5/0.75, style 0), fixed seed (best effort; generation is non-deterministic), previous_text/next_text or previous_request_ids when splitting a long read.
10. **Voice Design prompt**: "Native <Language>. <Gender>, <Age range>. <Quality level>. Persona: <2-5 words>. Emotion: <2-3 adjectives>." Preview text complements, never contradicts, the description; longer previews are more stable.
11. **Match video dialogue labels to the voice line** (Kling labels, Veo quoted line, Hedra delivery description).

Voice-line template and example: `craft-evidence-voice-props-sheets.md`.

## 5. Props: material, wear, weight, motion, sound

1. **Owner, age, routine first.** "Two years old, commutes every day" decides wear (Freund); the passport states age and use frequency.
2. **Metal or dielectric first.** Non-metals reflect about 4% head-on; raw metals 70-100%. Rust, paint and dirt on metal behave as non-metal: "Metal that is oxidized needs to be treated as dielectric."
3. **Roughness tells history**: handled areas polish smooth or scuff rough; prompt the finish per zone ("satin anodised body, polished bright on the thumb rest") (zone examples derived).
4. **Real colour values.** Non-metal base colour stays about 30-50 to 240 sRGB, never pure black or white; use measured values from physicallybased.info (CC0). Measured examples (linear RGB, IOR, roughness) for brass, copper, iron, steel, rubber, paper, glass, water, honey, coffee and skin: `craft-evidence-voice-props-sheets.md`.
5. **Translucency and liquids read through IOR and colour**, not glow (glass 1.52, water 1.33, honey 1.50, coffee 1.34).
6. **Wear map = contact + exposure + time.** Edges and corners knocked or scratched; grime in crevices; hand contact points polished or worn through (derived); sun-side fading and yellowing; traces like sticker residue. Every wear mark needs a written reason.
7. **Weather it, then pull back**: "dirty a prop too much, and then try to clean it as best you can" (Savage). For AI, test the heavy version in a still, then dial to the story level.
8. **Scale in mm, shown next to a hand or the character**; prop sheets show all angles and scale to character and environment (Lemay).
9. **Weight shows in timing.** Heavy things start and stop slowly; loose parts (straps, cables, cloth, hair, liquid) lag and keep moving after the mass stops. Natural motion follows arcs, mechanical can be straight. State inertia explicitly (Seedance).
10. **Sound as material pair + action + space** (derived from foley feet/moves/specifics): "steel keys on a glass desk, quick drop, small room".
11. **Never-change list and versions.** Lock silhouette, colour, logo position, a specific dent. Keep one approved reference per state (new, used, damaged) and never mix states in a scene (AI part derived; productions keep multiples at different breakdown levels).
12. **Functional plausibility**: strings, buttons, hinges, screws, text and logos countable and sensible.

Prop-passport template: `craft-evidence-voice-props-sheets.md`.

## 6. Turnaround and model sheet conventions

1. **Views**: at minimum front, 3/4 front, side, back; full set adds 3/4 back.
2. **Orthographic, no perspective**: "orthographic, flat front-on camera, no lens distortion, same scale in every view".
3. **Same scale, one ground line, horizontal guides** at head top, eyes, chin, shoulders, waist, knees, feet; a ruler across the sheet must line every feature up in every view.
4. **Neutral pose for 3D, personality for 2D.** T-pose or A-pose for 3D (MetaHuman standardises on A-pose; A-pose preferred for shoulders is practitioner claim, unverified as a standard). For AI image-to-video, relaxed A-pose or natural standing, arms slightly away from the body (derived).
5. **Line-up sheet**: whole cast plus key props on one ground line, heights marked.
6. **Expression sheet**: key expressions and mouth positions for dialogue, how far they go without going off model; for AI, the six expressions of section 3 at the same lighting, angle and head size.
7. **Hand sheet**: hands and feet separately; for AI, open hand, fist, grip on the hero prop, pointing, relaxed.
8. **Prop sheet**: every prop touched, all angles, scale to the character.
9. **Colour keys and colour script**: palette swatches plus scene-by-scene mood script; palette identical across sheets.
10. **Solve design in silhouette**, interiors with shadow shapes, 3/4 first (TF2).
11. **The sheet is the source of truth** that keeps characters on model.
12. **AI checks (derived)**: same face identity in every view (eye spacing, nose, hairline); same costume detail counts (buttons, pockets, wear); back-view inventions match the front; no perspective foreshortening between views; plain neutral background; even flat light.

Sheet-pack template: `craft-evidence-voice-props-sheets.md`.

## Detail Files

All three sit beside this file in `references/`.

- `craft-evidence-design-slop.md` — full section 1-2 rules, character-card template, all sources with URLs and verbatim quotes, and unverified items. Open with `muse.read` when designing a character or checking a frame against the slop list and you need the evidence or exact wording.
- `craft-evidence-acting.md` — full section 3: FACS AU names and intensities, the six expressions with per-expression tells and prompt phrases, official model-guide quotes, performance-line template, sources and unverified items. Open with `muse.read` when writing a performance line or expression sheet.
- `craft-evidence-voice-props-sheets.md` — full sections 4-6: speech-rate table, voice-line and prop-passport and sheet-pack templates, measured PBR material values, sources with quotes, unverified items, and the ten best sources with runners-up. Open with `muse.read` when setting a voice line, prop passport or sheet pack, or citing a source.
