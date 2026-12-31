# Craft evidence detail: character design and AI slop tells

Full rules, templates, sources and verbatim quotes behind sections 1-2 of `craft-evidence.md`. Open when designing a character, writing the character card, or checking a frame against the slop list and you need the evidence or exact wording.

Compiled 2026-11-03 from opened sources; WebFetch quotes may drift slightly, PDF quotes are exact. **unverified** = not confirmed on an opened page; **(derived)** = synthesis, not one source's claim. Each section: numbered checkable rules, template, sources with URL + quote.

---

## 1. Character design that is not generic

### Rules (checkable)

1. **Design from story and job first, looks last.** Before any image prompt, write 5 lines: job/role, what they carry every day, how long they have owned their main clothes, what they want in this video, what is in their way. Check: every visible item on the character can be traced to one of those lines. (Landis: "we're creating the people in the story"; Freund: "Every person I encounter is a collection of what they carry and what they wear"; Carter: "costume design is storytelling"; Hagen's questions.)
2. **Silhouette test.** Fill the character's full-body render with flat black on white. A stranger must name the character (or at least their role) from the black shape alone, and the cast must not be confused with each other. Check: put all cast silhouettes side by side; no two share the same outline. (Valve TF2: "Character Silhouette - Building block of character design - Identifiable at first read"; Riot: "Silhouettes are the single most important thing for champion recognition".)
3. **One defining primary feature, placed in the silhouette.** Pick one signature item or shape (a hat, a tool, a cut of coat, a hair shape) that shows their "source of power" or job, and make it break the outline. Never remove it in later shots or outfits. (Riot: "a defining primary characteristic that's unique to that champion"; "A champion's primary feature should never be removed or significantly altered in any skin.")
4. **Shape language on purpose, not by default.** Choose a dominant shape for the body and face (round = approachable, square = sturdy/reliable, triangle = sharp/dangerous) and a secondary shape for contrast; mixing is allowed and can be used to mislead. Check: you can name the dominant shape and say why. (Walt Disney Family Museum shape-language guide.)
5. **Detail hierarchy: big, medium, small.** Put detail only where the eye should go (face, hands, the signature item); leave rest areas plain. Check: squint at the frame; detail clusters in 1 to 3 places, not everywhere. (Teguh, Riot character artist: "Having detail everywhere is as good as having no detail at all.") Value contrast is highest where the action is (TF2: "Highest contrast at chest level, where weapon is held"; "Gradient from dark feet to light chest").
6. **Proportion carries age and type.** State proportions in numbers (height in cm, head-heights, eye line). Moving features changes the read: per Teguh, "a higher eye height relative to the nose and mouth will shift the character to look a bit more aged" while "bigger eyes bring out a much younger, more exaggerated look."
7. **No twins (asymmetry).** Do not let left and right sides mirror each other in pose, face or costume. Add at least two deliberate asymmetries (a parting, a scar, one rolled sleeve, a bag worn on one side, uneven wear). (Thomas & Johnston warned against "twins", via Wikipedia's 12 principles.)
8. **One flaw, one signature detail.** Give each character one physical imperfection that real people have (a chipped tooth, uneven brows, a nose bump, acne scars, freckles, reading glasses marks) and one personal object/detail with a story. **(derived)** from rules 3 and 7 and from the AI-face findings in section 2 (AI faces are "more average" and too attractive; a flaw moves the face away from the average).
9. **Costume logic: clothes are history.** For each garment write: when bought, how often worn, what work it has done, how it is cared for. Wear goes where the body acts on the cloth: "Where do they lean? Where do they sweat?" (breakdown artist, Upstage Review). New vs old is a story choice: Freund's briefcase "commutes every day on the train, so it's rubbed around on the floor every day" vs one "bought last week and is guarding it carefully, so there's almost no aging to it."
10. **Wear map for clothes (derived from the sources above + Substance wear generators in section 5 of `craft-evidence-voice-props-sheets.md`):** elbows, knees, seat, cuffs, collar edge, hem, pocket mouths, where a bag strap crosses the shoulder, toe and heel of shoes; sweat at collar and underarms; fading on sun-facing surfaces (shoulders, hat crown); dirt in seams and creases. Check: at least 3 wear marks visible in a medium shot, each explainable.
11. **Layering and function fit the world.** Clothing must work for the setting and job (Summers: "Layering is essential"; Carter for Shuri's lab: protective layers for the work, not fashion defaults).
12. **Character colour: a fixed palette, a colour script for change.** Lock 3 to 5 swatches per character (skin, hair, main garment, accent, signature item) as hex + name. Change colour only along a written colour script for the story, not shot by shot. (Eggleston: "A Color Script is a shorthand version of the film that covers the emotions of the film in color and light.") Team or role can be colour-coded (TF2 read hierarchy: "Team - Friend or Foe? Color").
13. **Interior shapes echo the silhouette.** Folds, seams and shadow shapes should repeat the outline's main shape (TF2: "interior details such as clothing folds are chosen to echo silhouette shapes").
14. **Stop when it reads.** Design the 3/4 view first, then the rest (TF2: "Work out design in three quarter pose"). Stanchfield's caution against early detail applies: "Doodling with detail will cause you to lose that first impression."

### Template: character card (one per character)

```
ID: A1  Name:            Age:     Height (cm):   Build:
Story job (1 line):      Daily routine (1 line):  Wants now / obstacle:
Silhouette: dominant shape ___ ; secondary shape ___ ; primary feature that breaks the outline ___
Signature detail (with story): ___      One flaw: ___
Proportions: head-heights ___ ; eye line ___ ; notable asymmetries (>=2): ___
Face specifics (no beauty words): skin texture ___ ; brows ___ ; nose ___ ; teeth ___ ; hair (texture, flyaways) ___
Wardrobe (each item): garment | age | how worn | wear map | care
Palette (3-5 swatches, hex): skin ___ hair ___ main ___ accent ___ signature ___
Never change: ___ (primary feature, palette, scars, logo placement)
```

### Sources

- Valve, Jason Mitchell et al., "Stylization with a Purpose: The Illustrative World of Team Fortress 2", GDC 2008 PDF: https://cdn.fastly.steamstatic.com/apps/valve/2008/GDC2008_StylizationWithAPurpose_TF2.pdf
  - Verbatim: "Read Hierarchy • Team – Friend or Foe? • Color • Class – Run or Attack? • Distinctive silhouettes • Body proportions • Weapons"; "Highest contrast at chest level, where weapon is held • Gradient from dark feet to light chest"; "interior details such as clothing folds are chosen to echo silhouette shapes"; "Character Silhouette • Building block of character design • Identifiable at first read"; "Work out design in three quarter pose"; "Model Sheet ... Solve design problems using silhouette only".
- Riot Games, "Game clarity in League of Legends": https://www.leagueoflegends.com/en-us/news/dev/clarity-in-league/
  - "Silhouettes are the single most important thing for champion recognition in League. This is basically a champion's shadow: What do they look like shrouded in darkness?"; "a defining primary characteristic that's unique to that champion"; silhouette should "highlight their source of power"; "A champion's primary feature should never be removed or significantly altered in any skin."
- Walt Disney Family Museum, "Shape Language" educator PDF: https://waltdisney.org/sites/default/files/2020-04/T&T_ShapeLang_v9.pdf
  - Verbatim: "shapes can tell a story, show personality, and illicit an emotional response in the viewer without using any words"; "Circles and ovals are great to use for friendly faces"; "Square off things like jaws, shoulders, and even hands—they not only feel strong, but can feel difficult to move"; "Triangles are sharp. Exaggerating the size and length of these shapes can heighten fear"; "Circles, squares, and triangles don't always mean one thing. There might be times when shapes are used to disguise the purpose".
- Tommy Gunardi Teguh (3D character artist, Riot Games), 80.lv: https://80.lv/articles/character-design-shape-language-and-readability/
  - "Strong shape language helps push a character's appeal and personality."; "Having detail everywhere is as good as having no detail at all."; "a higher eye height relative to the nose and mouth will shift the character to look a bit more aged".
- Wikipedia, "Twelve basic principles of animation" (summarises Thomas & Johnston 1981): https://en.wikipedia.org/wiki/Twelve_basic_principles_of_animation
  - Solid drawing: "Johnston and Thomas warned against creating 'twins'—characters whose left and right sides mirror each other."
- Deborah Nadoolman Landis, Daily Bruin Q&A (2024): https://dailybruin.com/2024/12/05/qa-costume-designer-deborah-nadoolman-landis-talks-career-impact-of-work
  - "we're creating the people in the story"; "costume designers don't need to know how to sew, we need to know how to read"; "You can't design without doing research".
- Landis, NBC DFW: https://www.nbcdfw.com/local/costume-designer-author-landis-brings-dressed-to-dma/2114704/?amp=1
  - "the story always comes first. Glamour is just one tool that a director has to tell the story."
- Ruth E. Carter, ACMI: https://www.acmi.net.au/stories-and-ideas/ruth-e-carter/
  - "Research allows you to understand what you're looking at."; "costume design is storytelling."
- Ruth E. Carter, Black Enterprise: https://blackenterprise.com/meet-the-hollywood-costume-designer-behind-marvels-black-panther/
  - "First, I read through the scenes of the scripts. I get into the words and the characters."
- Ellen Freund (property master, Mad Men), NEA Arts magazine: https://www.arts.gov/stories/magazine/2016/4/making-art-happen/making-character-whole
  - "Every person I encounter is a collection of what they carry and what they wear."; "Each character has objects that make that character whole."; briefcase quotes in rule 9.
- Breakdown artist interview, Upstage Review "Everything new is old again": https://www.upstagereview.org/post/everything-new-is-old-again
  - "You have to be an artist and figure out the actors' anatomies. Where do they lean? Where do they sweat?"; "Breakdown involves taking the 'newness' out of a garment ... Distressing involves huge changes in a costume's appearance – the result of time and physical stress."
- Warner Bros. Studio Tour, costume distressing resource: https://www.wbstudiotour.co.uk/resources/costume-distressing/
  - "As the action happens, the costumes become more damaged. Look at the costume closely and think about the story being told."
- Cynthia Summers (costume designer, The Last of Us), The Art of Costume: https://theartofcostume.com/2023/12/18/the-costumes-of-the-last-of-us-a-written-history-with-costume-designer-cynthia-summers/
  - "Layering is essential"; "When you've got 30 shirts to get through all of the action he goes through, especially in this show with his stunt double, it goes through different levels of breakdown."
- Ralph Eggleston (Pixar), AWN: https://www.awn.com/animationworld/ralph-eggleston-talks-inside-out
  - "A Color Script is a shorthand version of the film that covers the emotions of the film in color and light."
- Walt Stanchfield lessons, Signal v. Noise: https://signalvnoise.com/posts/153-forget-the-detail-and-other-animation-inspired-lessons
  - "Doodling with detail will cause you to lose that first impression."; "Any line or shape you put down on the paper should mean something to the pose."
- GDC Vault, "The Art of Overwatch: Evolving a Legacy" (Petras, Tsang): https://gdcvault.com/play/1024268/The-Art-of-Overwatch-Evolving (session page only; talk content not reviewed; **unverified** beyond the description).
- **Unverified / not reached:** Tom Bancroft, *Creating Characters with Personality* (character hierarchy; only bookseller blurbs seen); Stephen Silver "Five Phases" (story, gesture, design, form, details) appears only in a search snippet; Marcos Mateu-Mestre not consulted; Disney "work in silhouette" quote seen only in a search snippet.

---

## 2. What makes AI characters look like slop (checkable tells)

### Evidence in one paragraph
Generated faces drift to the statistical middle: more average, more symmetric, more attractive, younger, lighter-skinned. People mistake these "average" faces for real ones (AI hyperrealism), so averageness is not a realism win, it is a sameness problem. Diffusion images also carry style artifacts: waxy or glossy skin, glossy eyes, over-soft windswept hair, a "cinematic" look, glitchy clothing details, and objects that do not work.

### Slop checklist (each item is a yes/no check on a frame or clip)

Face and body
1. **Waxy, shiny, glossy or plastic skin**, no pores, no uneven tone. (Kamali et al.)
2. **Glossy or hollow eyes**: overly shiny reflections, misaligned or non-round pupils, "empty gaze". (Kamali et al.)
3. **Hair too soft and windswept** while the rest of the frame is still; hair resolution or colour differs from the rest. (Kamali et al.)
4. **Average, symmetric, attractive face** with no distinctive feature: could be anyone. (Miller et al. via BPS/ANU: AI faces "more average (and therefore less distinctive)"; higher attractiveness was a valid AI cue; Thomas & Johnston "twins".)
5. **Demographic default**: young, light-skinned, slim, unless the prompt fought it. Dinkar et al.: "86.5% of generated images depicted people with lighter skin tones ... 74% were rated as being in a younger age demographic." Bianchi et al.: stereotypes appear "regardless of whether prompts explicitly mention identity". Zhou et al.: women "younger with more smiles and happiness", men "older" with "more neutral expressions and anger". arXiv 2602.00032: "All models show strong overrepresentation of young faces".
6. **The same smile**: lips only (AU12) with no cheek raise or crow's feet (AU6), and a smile that drops off abruptly. (Ekman: Pan-Am vs Duchenne; "The smile may drop off the face too abruptly.")
7. **Teeth**: unlikely alignment, wrong count, teeth overlapping lips. (Kamali et al.)
8. **Hands**: extra or missing fingers, detached thumb. (Kamali et al.)
9. **Frozen upper face while talking**: mouth moves, brows/lids/forehead do not. Tinwell et al. found this "exaggerates the uncanny", "significantly so for fear, sadness, disgust, and surprise".

Wardrobe and props
10. **Clothes straight off the rack**: no creases at elbows/knees, no fading, no lint, no stretch at pockets. **(derived)** from costume sources (wear is where bodies act on cloth; aging must match the story) and Kamali's "too perfect" style artifacts.
11. **Glitched clothing details**: atypical stitching, plaid lines not straight, a strap that merges into the shirt, odd buckles. (Kamali et al.)
12. **Perfect, factory-new props** where the story says they are used daily (Freund briefcase rule). **(derived)**
13. **Dysfunctional objects**: misaligned racket strings, wrong number of guitar strings, impossible mechanisms. (Kamali et al.)
14. **Fake text and logos**: glyph-like letters in no real language. (Kamali et al.)

Scene and style
15. **Over-cinematic**: unnaturally dramatic, picturesque light for an ordinary moment. (Kamali et al. "Cinematization"; guiding question "Does the scene look unnaturally dramatic and cinematic?")
16. **Detail or resolution mismatch** between subjects or parts of the image. (Kamali et al.)
17. **Sociocultural or historical implausibility** (wrong era detail, wrong clothing for place). (Kamali et al. category 5.)

### Counter-rules for prompts (derived)
- Replace beauty words ("beautiful", "flawless", "perfect skin", "8K", "cinematic") with specific, observable features: "visible pores on the nose, faint acne scars on the cheeks, slightly crooked lower teeth, uneven eyebrows, flyaway hairs at the crown".
- State age, skin tone, body type and an ordinary job explicitly; do not rely on defaults (Bianchi et al. show defaults are stereotyped; mitigation by counter-prompting is partial).
- Ask for ordinary light that matches the location (overhead office fluorescent, overcast window light) unless the story needs drama.
- Name wear: "collar slightly frayed, elbows shiny from wear, faded shoulders".
- Approve stills before video; check the list above on the still (matches team practice "stills before animation").

### Sources
- Kamali, Nakamura, Chatzimparmpas, Hullman, Groh, "How to Distinguish AI-Generated Images from Authentic Photographs" (2024): https://arxiv.org/abs/2406.08651 (PDF https://arxiv.org/pdf/2406.08651)
  - Verbatim: "AI-generated images often look a bit too perfect. The people may have glossy, shiny skin, windswept hair, and they may look like a photo in a magazine or a scene from a movie."; "The texture of their skin can often be characterized as waxy, shiny, cartoonish, or glossy."; "People in AI-generated images may have misaligned pupils, pupils that aren't circular, unnaturally glossy eyes, or what may feel like an empty gaze."; "hair can look excessively soft, fine-grained and windswept in a way that is not consistent with the scene."; "Small details in clothing often look glitched and distorted."; "Atypical stitching on the denim jacket and irregular stripes on the shirt. The backpack strap also becomes a part of the shirt."; "AI-generated text can appear glyph-like"; caveat: "professional photographs are often shot and edited to look clean and cinematic in similar ways".
- Miller et al., "AI Hyperrealism" (Psychological Science 2023), ANU repository: https://openresearch-repository.anu.edu.au/items/9f3aa103-8567-43aa-ad01-2290f140a2fc/full
  - "White AI faces are judged as human more often than actual human faces—a phenomenon we term AI hyperrealism."
- BPS Research Digest on the same study: https://bps.org.uk/research-digest/ai-faces-seem-realer-real
  - "AI faces were in fact more average (and therefore less distinctive) than real human faces"; participants "correctly used higher ratings of attractiveness, however, as being more suggestive of an AI than a human face"; generator: "StyleGAN2".
- Dinkar, Jiang, Abercrombie, Konstas, "Erasing 'Ugly' from the Internet" (2025): https://arxiv.org/abs/2511.00749v2
  - "86.5% of generated images depicted people with lighter skin tones, 22% contained explicit content despite Safe for Work (SFW) training, and 74% were rated as being in a younger age demographic."
- Bianchi et al., "Easily Accessible Text-to-Image Generation Amplifies Demographic Stereotypes at Large Scale" (FAccT 2023): https://arxiv.org/abs/2211.03759
  - "Stereotypes are present regardless of whether prompts explicitly mention identity and demographic language or avoid such language. Moreover, stereotypes persist despite mitigation strategies".
- Zhou et al., "Bias in Generative AI" (2024): https://arxiv.org/abs/2403.02726
  - women "were depicted as younger with more smiles and happiness, while men were depicted as older" with "more neutral expressions and anger".
- "Happy Young Women, Grumpy Old Men? Emotion-Driven Demographic Biases in Synthetic Face Generation" (2026): https://arxiv.org/html/2602.00032
  - "All models show strong overrepresentation of young faces, and most also overrepresent White-coded individuals."; "negatively valenced emotions (including sadness and fear) consistently shift outputs toward White, middle-aged, male-coded faces."
- The Persistent, "AI Skews Beautiful": https://www.thepersistent.com/beauty-generative-ai-uncanny-valley-self-esteem/
  - AI women have "flawless skin, thick lashes, big eyes, and preternaturally symmetrical faces"; cites a Washington Post analysis where "a normal woman" prompts gave women who were "thin; 98% had light skin" (Washington Post original **not opened, unverified**).
- Tinwell et al., "Facial expression of emotion and perception of the Uncanny Valley in virtual characters" (Computers in Human Behavior 2011): https://vbn.aau.dk/ws/files/63140615/Facial_expression_of_emotion_and_perception.pdf
  - Verbatim: "a lack of facial expression in the upper parts of the face during speech exaggerates the uncanny by inhibiting effective communication of the perceived emotion, significantly so for fear, sadness, disgust, and surprise but not for anger and happiness."
