# Craft evidence detail: acting and emotion

Full rules, FACS cheat sheet, the six expressions with physical tells, model-guide wording, performance-line template, sources and verbatim quotes behind section 3 of `craft-evidence.md`. Open when writing a performance line or an expression sheet.

Compiled 2026-11-03 from opened sources; WebFetch quotes may drift slightly, PDF quotes are exact. **unverified** = not confirmed on an opened page; **(derived)** = synthesis, not one source's claim. Each section: numbered checkable rules, template, sources with URL + quote.

---

## 3. Acting and emotion that read as real

### Core acting rules (for writing the performance line of a prompt)

1. **Every shot has: objective, obstacle, action.** Write "wants ___, but ___, so she ___". (Hagen: "What do I want?", "What is in my way?", "What do I do to get what I want?"; Hooks notes: "An action pursues a longer term objective"; "A scene should have conflict, otherwise known as an obstacle.")
2. **Thought before emotion, emotion before action.** Order the prompt beats: a cue happens, the character notices (eyes move first), the thought lands (a pause), then the face changes, then the body acts. (Hooks: "Thinking tends to lead to conclusions, and emotion tends to lead to action.")
3. **Play one action until something changes it.** One action verb per beat; switch only on a new cue. (Hooks: "Your character should play an action until something happens to make him play a different action.")
4. **Acting is reacting.** In dialogue, write the listener's reaction as carefully as the speaker's line. (Hooks: "Acting is doing; acting is also reacting"; Meisner: lines delivered only after something prompted them; "living truthfully under imaginary circumstances".)
5. **Given circumstances in the prompt.** Who, where, what time, what just happened before the shot. (Hagen's nine questions.)
6. **Describe physical behaviour, never abstract emotion words alone.** Seedance 2.0 official guide: "Use specific physical details to express emotions, replacing abstract words such as 'very sad' and 'extremely angry.'" Runway: "Instead of abstract concepts, use clear, observable descriptions."
7. **Upper face must move when the character talks.** Name a brow or lid action in every speaking shot. (Tinwell et al.; Ekman via Tinwell: brows are "batons" for emphasis.)
8. **Small, slow, continuous movements beat big ones.** Seedance: "Prioritize slow, gentle, coherent subtle movements, and try to avoid high-burst, large-dynamic actions". Hooks: "Yelling is a weak acting choice." Hedra: the model "sometimes generates overly dramatic hand gestures" so restrain movement in the prompt.
9. **Timing tells.** Genuine expressions have smooth onset and offset; a smile that "drop[s] off the face too abruptly" reads false (Ekman blog). Surprise is "the briefest of all the emotions, lasting a few seconds at most" (Ekman). Krumhuber & Manstead found asymmetry, apex duration and other facial actions predicted genuineness better than AU6 alone, and that judges were worse on static than dynamic displays, so judge emotions on motion, not stills.
10. **Eyes.** Blink at human rates: about 17/min at rest, 26/min in conversation, 4.5/min when reading (Bentivoglio et al.). Thinking makes people look away: gaze aversion rises with cognitive difficulty and helps performance (Glenberg et al. 1998, summarised by Doherty-Sneddon). Listeners look at the speaker much more than speakers look at listeners (75% vs 40% in one study; Argyle 1975 as cited in Frontiers 2016). Speakers look up at the listener at key points and the listener answers with "mhm" or a nod in that "gaze window" (Bavelas et al.).
11. **Breath is part of the emotion.** Respiration tracks "calm-excitement, relaxation-tenseness" (Boiten et al.). Sighs "both express and induce relief from stress" (Vlemincx et al.).
12. **Micro-expressions are short.** A micro-expression "will typically last less than 1/2 of a second" (Wikipedia; Ekman-derived). Use them for leaks of a hidden feeling (suppressed anger, contempt), not as the main performance.

### FACS cheat sheet (EMFACS prototypes, Wikipedia)
Happiness 6+12; Sadness 1+4+15; Surprise 1+2+5B+26; Fear 1+2+4+5+7+20+26; Anger 4+5+7+23; Disgust 9+15+17; Contempt R12A+R14A (R = right side only, A = trace intensity).
AU names: 1 inner brow raiser; 2 outer brow raiser; 4 brow lowerer; 5 upper lid raiser; 6 cheek raiser (orbicularis oculi, orbital part); 7 lid tightener; 9 nose wrinkler; 12 lip corner puller (zygomaticus major); 14 dimpler (buccinator); 15 lip corner depressor; 17 chin raiser; 20 lip stretcher; 23 lip tightener; 24 lip pressor; 25 lips part; 26 jaw drop; 45 blink. Intensity A trace, B slight, C marked, D severe, E maximum.
Duchenne smile = AU6 + AU12; "the insincere and voluntary Pan-Am smile: contraction of zygomatic major alone" (Wikipedia FACS). Why fakes lack AU6: the orbital part of orbicularis oculi is mostly involuntary in enjoyment; Ekman, Davidson & Friesen 1990 found the D smile "related to enjoyment" and "other smiling was not". Nuance: Krumhuber & Manstead 2009 observed "Similar amounts of D and non-Duchenne (ND) smiles" when smiles were posed vs spontaneous, so AU6 is necessary for a good smile on screen but not proof of a felt one; timing and symmetry matter too.

### The six expressions for video (and why these six)
Chosen because they cover what dialogue video actually needs and where models fail most:
- **Neutral listening**: most screen time in a two-person scene is reaction; listeners hold gaze ~75% of the time, so a wrong listening face is visible for long stretches.
- **Genuine laugh**: the most common positive beat in ads and skits; the Pan-Am smile is the classic AI tell.
- **Suppressed anger**: drama lives in held-back feeling; models over-act anger into shouting.
- **Worry**: low-arousal negative emotion that depends on the upper face (inner brows), exactly what Tinwell shows gets lost.
- **Surprise**: the hook beat of short-form video; it must be brief, models tend to hold it.
- **Contempt / smug**: the only unilateral expression (Ekman), so it directly tests the model's symmetry bias; essential for rivals, villains, comedy.
(Plain happiness, sadness, fear and disgust are covered as components: laugh includes happiness, worry borrows sadness/fear brows.)

For each: cause, then physical tells. "Unverified" marks tells I could not confirm on an opened source; they are common acting/animation practice.

**1. Neutral listening**
- Cause: someone else is talking and the character wants to understand (objective) while waiting for a turn.
- Brow: mostly at rest; brief inner/outer brow raise (AU1+2, trace) at news or questions (brow "batons", Ekman via Tinwell).
- Eyes: on the speaker most of the time (listener gaze ~75%); blinks around 17 to 26 per minute; short glance away only when thinking about what was said (gaze aversion with cognitive load).
- Mouth: lips closed and relaxed, no smile held; small "mhm" (AU25 lips part briefly) in the speaker's gaze window (Bavelas).
- Head: small nods timed to the speaker's look (Bavelas: "'mhm,' a nod, or other reaction during this period"); slight head tilt (unverified).
- Hands: still, or one slow self-touch (unverified).
- Breath: slow, quiet, through the nose (unverified); an audible in-breath just before taking the turn (unverified).
- Prompt phrase: "listening quietly, eyes on him, nods twice when he looks at her, blinks naturally" (OmniHuman/Hedra advise explicit verbs like "listening quietly").

**2. Genuine laugh**
- Cause: something unexpected but harmless, usually social banter; Provine found "most of what we laugh at in life is not particularly funny or clever".
- Brow: relaxed or slightly lowered by the cheek push (Seedance joy: "brows and eyes relaxing").
- Eyes: narrowed by raised cheeks, crow's feet, lower-lid bulge: AU6 + AU12 (Ekman: false smiles do not show "raised cheeks, bagged skin below the eyes, crow's feet wrinkles").
- Mouth: lip corners pulled up and back, jaw drops on each laugh burst (AU25/26); smile fades smoothly, not abruptly.
- Head: tips back or forward with the bursts; shoulders shake (unverified).
- Hands: may cover mouth or touch chest (unverified).
- Breath and sound: laugh comes at the end of a phrase, not mid-phrase (Provine "punctuation effect"); bursts of notes "each note lasting about 75 milliseconds and separated by rests of 210 milliseconds"; genuine laughs have "higher and more variable" pitch than posed ones (Pinheiro et al.); a recovery inhale after (unverified).
- Timing: onset fast, offset gradual; symmetric face.

**3. Suppressed anger**
- Cause: interference, injustice, threat, betrayal (Ekman triggers) and a reason not to show it (boss, child, camera): objective = keep control.
- Brow: lowered and drawn together (AU4), held low.
- Eyes: hard stare, lids tightened (AU7) and upper lid slightly raised (AU5) ("the eyes glare", Ekman); fewer blinks (unverified).
- Mouth: lips pressed thin (AU23/24, "narrowing of the lip corners", Ekman); jaw clenched, masseter bulge (Seedance anger row "jawline tense").
- Head: very still; chin down (unverified).
- Hands: grip something (cup, pen, table edge) or a fist kept low (Seedance anger row "both fists clenched", scaled down).
- Breath: held, then a long controlled exhale through the nose (unverified); voice "may have sharp edge to it" when controlled (Ekman).
- Leak: a micro-expression of full anger under 0.5 s, or a polite smile with "traces of muscular actions associated with" anger (Ekman, Friesen & O'Sullivan 1988 masking smiles).

**4. Worry**
- Cause: a possible harm that has not happened yet ("threat of harm, real or imagined", Ekman fear; persistent fear = anxiety).
- Brow: inner corners raised and pulled together (AU1+AU4): "the angling-up of the inner corners of the eyebrows ... especially difficult to fake" (Ekman sadness; same brow appears in fear 1+2+4).
- Eyes: glance away and back, checking (Seedance anxiety row "eyes darting away"; gaze aversion while thinking); blink rate up (unverified).
- Mouth: lips pressed or lower lip bitten; slight lip stretch (AU20) at peaks (FACS fear component).
- Head: slightly down, small turns toward the source of worry (unverified).
- Hands: fidget: Seedance official row "frequently checking the watch, fingers constantly tapping the tabletop, rapid breathing, eyes darting away, unconsciously biting fingernails".
- Breath: faster, shallower, upper chest (Seedance "rapid breathing"; Boiten tenseness dimension).

**5. Surprise**
- Cause: "sudden and unexpected occurrences" (Ekman), e.g. a loud sound, someone appearing.
- Brow: raised high and curved (AU1+2), forehead wrinkles across.
- Eyes: upper lids raised (AU5B, slight-to-moderate), whites above the iris for a moment; less sclera than fear (Ekman fear: upper lid "lifted higher in fear than in surprise").
- Mouth: jaw drops, lips slack and open (AU26), "more open and slack" than fear (Ekman).
- Head: small pull back (unverified).
- Hands: freeze mid-action, then rise (unverified).
- Breath: quick in-breath / gasp (ElevenLabs tag [gasps] exists; physiological claim unverified).
- Timing: peaks fast and resolves within "a few seconds at most" into another emotion (Ekman). Do not hold the surprise face for the whole clip.

**6. Contempt / smug**
- Cause: "immoral action by a person or group of people to whom you feel superior" (Ekman); "I'm better than you and you are lesser than me".
- Brow: neutral or one brow slightly raised (unverified).
- Eyes: steady, maybe lids slightly lowered (unverified); eye roll in comedy (unverified).
- Mouth: one lip corner tightened and pulled up, dimple on that side only (R12A+R14A); "the only emotion with a unilateral facial expression" (Ekman).
- Head: slight tilt back, looking down the nose (unverified).
- Hands: still, relaxed; arms may fold (unverified).
- Breath/voice: short nasal exhale (a "huh") (unverified); ElevenLabs [sarcastic] tag.

### What video models get wrong (checks)
1. Mouth-only emotion: lips move, brows and lids do not (Tinwell). Check: freeze 3 frames during speech; brows or lids differ between them.
2. Pan-Am smile: AU12 without AU6; or smile that snaps off. Check the eyes at the smile's peak.
3. Over-acting and big gestures: wide arm moves, shouting, constant head bobbing (Hedra notes "overly dramatic hand gestures"; Seedance advises small movements).
4. Held expressions: surprise or laughter held for the whole 5 to 8 s clip. Check: expression changes at least once per beat.
5. Symmetric contempt or symmetric "smirk". Check: one side only.
6. Mismatched eyes and mouth: smiling mouth with sad or blank eyes, or gaze that drifts to nowhere (Kamali "empty gaze"). Check eye target per beat.
7. Unnatural blinking: none for long stretches or perfectly rhythmic (Bentivoglio rates as reference; "perfectly rhythmic blinking" as a tell is from vendor blogs, **unverified**).
8. Listener frozen: the non-speaking character has no nods or reactions (Bavelas).
9. Abstract prompts: "she is sad" produces stock sad (Seedance, Runway advice).
10. Demographic drift with emotion: asking for "angry" or "sad" shifts face toward older male (arXiv 2602.00032). Keep identity locked with reference images when changing emotion.

### What official model guides say about describing performance
- Veo 3.1 (Google Cloud blog): formula "[Cinematography] + [Subject] + [Action] + [Context] + [Style & Ambiance]"; dialogue in quotes: "Use quotation marks for specific speech (e.g., A woman says, "We have to leave now.")."; example performance wording "A slight, mysterious smile plays on her lips"; "Ingredients to Video: Provide reference images of a scene, character, object, or style to maintain a consistent aesthetic across multiple shots."
- Kling 3.0 (fal prompting guide, hosted provider, not Kling's own site): "Character labels must be unique and consistent. Avoid pronouns or synonyms."; "Bind dialogue to a character's unique actions. Describe the action first, then the dialogue."; voice labels like "[Character, raspy deep voice]".
- Seedance 2.0 (BytePlus official prompt guide): actions "specific to body parts such as hands, legs, head, shoulders, and back, while also supplementing descriptions of range, speed, and force"; "Prioritize slow, gentle, coherent subtle movements"; "Specify the inertia and continuity between preceding and following actions"; "Use specific physical details to express emotions, replacing abstract words"; official examples: Joy "the corners of the mouth rising uncontrollably, brows and eyes relaxing, steps becoming light, unconsciously humming a tune"; Nervousness/anxiety (quoted above); Relief "letting out a long breath, tense shoulders completely relaxing, a long-lost faint smile appearing on the face, looking up toward the distance"; Sadness "lowering the head, shoulders trembling slightly, eyes reddening, fingers unconsciously clutching the corner of clothing, tears welling in the eyes but not falling"; Anger "both fists clenched, jawline tense, chest heaving violently, eyes as sharp as knives, squeezing words out through gritted teeth".
- Runway (Academy prompting guide): "Avoid ambiguous or conceptual language Be specific and concrete. Instead of abstract concepts, use clear, observable descriptions."; "Use positive phrasing"; "Avoid conflicting instructions".
- Runway Act-Two: help-center pages returned 403; "match direction and screen space of driving video and character" and "clear facial expressions, good lighting" come from search snippets only (**unverified**).
- Hedra Character-3: "Describe the delivery ... (e.g., 'speaking in a calm, steady voice')"; "Your audio quality heavily dictates the output. Use clean speech"; restrain over-dramatic gestures in the prompt; "generating a library of approved character angles helps maintain consistency."
- OmniHuman 1.5 (Hedra model page): "Structure your prompts sequentially: [Camera movement] + [Emotion] + [Speaking state] + [Specific actions]"; "Focus entirely on movement, behavior, and camera direction"; "add explicit verbs like 'speaking,' 'singing,' or 'listening quietly'". Dreamina page example: "background characters react subtly with expressions and gestures".

### Template: performance line (one per shot)
```
[Shot/camera]. [Character label, never a pronoun], wants [objective] but [obstacle].
Beat 1 (0-2s): cue -> eyes [target/move] -> [brow AU-level description] -> [mouth] ; hands [specific]; breath [specific].
Beat 2 (2-5s): action verb [one] ; line: "..." delivered [pace, volume, quality].
Listener: [nods / mhm in gaze window / glance away when thinking].
Keep: upper face moves while speaking; small slow movements; no shouting unless scripted.
```

### Sources
- Wikipedia, Facial Action Coding System: https://en.wikipedia.org/wiki/Facial_Action_Coding_System (EMFACS table, AU table, "Pan-Am smile" vs "Duchenne smile" quotes above).
- Ekman, Davidson & Friesen 1990, "The Duchenne smile: emotional expression and brain physiology II", PubMed: https://pubmed.ncbi.nlm.nih.gov/2319446/
  - Verbatim: "Smiling in which the muscle that orbits the eye is active in addition to the muscle that pulls the lip corners up (the Duchenne smile) was compared with other smiling ... the Duchenne smile was related to enjoyment ... and other smiling was not."
- Krumhuber & Manstead 2009, "Can Duchenne smiles be feigned?", PubMed: https://pubmed.ncbi.nlm.nih.gov/20001124/
  - Verbatim: "Similar amounts of D and non-Duchenne (ND) smiles were observed in these 2 conditions"; "The predictive value of the D smile ... was limited compared with other features such as asymmetry, apex duration, and nonpositive facial actions"; differentiation "impaired for static compared with dynamic displays".
- Ekman, Friesen & O'Sullivan 1988, "Smiles When Lying": https://humintell.com/wp-content/uploads/2022/04/Ekman-et-al-1988.pdf
  - Verbatim: "Smiles that included traces of muscular actions associated with disgust, fear, contempt, or sadness occurred more often when subjects were trying to mask negative emotions with a happy mask."
- Paul Ekman Group pages:
  - Smiling: https://www.paulekman.com/blog/science-of-smiling/ — "The smile may drop off the face too abruptly."; "the slight to moderate false smile will not show raised cheeks, bagged skin below the eyes, crow's feet wrinkles."
  - Contempt: https://www.paulekman.com/universal-emotions/what-is-contempt/ — "Contempt is the only emotion with a unilateral facial expression"; trigger "immoral action by a person or group of people to whom you feel superior."
  - Anger: https://www.paulekman.com/universal-emotions/what-is-anger/ — "In anger the eyebrows come down and together, the eyes glare, and there is a narrowing of the lip corners."; controlled anger "may have sharp edge to it".
  - Surprise: https://www.paulekman.com/universal-emotions/what-is-surprise/ — "In surprise, the eyebrows are raised but show more curve than seen in fear."; "Surprise is the briefest of all the emotions, lasting a few seconds at most."
  - Fear: https://www.paulekman.com/universal-emotions/what-is-fear/ — "upper eyelid is also lifted higher in fear than in surprise, exposing more sclera"; "lips are tensed and stretched in fear but more open and slack in surprise"; "The universal trigger for fear is the threat of harm, real or imagined."
  - Sadness: https://www.paulekman.com/universal-emotions/what-is-sadness/ — "One very strong and reliable sign of sadness is the angling-up of the inner corners of the eyebrows. Few people are able to manipulate these muscles voluntarily".
  - Enjoyment: https://www.paulekman.com/universal-emotions/what-is-enjoyment/ — Duchenne smile identified by "crows feet".
- Wikipedia, Microexpression: https://en.wikipedia.org/wiki/Microexpression — "a microexpression will typically last less than 1/2 of a second"; "emotions typically last 0.5–4.0 seconds". (Common "1/25 to 1/5 s" figure: search snippets only, **unverified**.)
- Bentivoglio et al. 1997, blink rate, PubMed: https://pubmed.ncbi.nlm.nih.gov/9399231/ — verbatim: "Mean BR at rest was 17 blinks/min, during conversation it increased to 26, and it was as low as 4.5 while reading."
- Doherty-Sneddon (Univ. of Stirling) article for The Psychologist: https://www.stir.ac.uk/research/hub/file/808611 — verbatim: "adults avert their gaze from other people's faces more when they're dealing with difficult questions and this typically improves accuracy of response (Glenberg, Schroeder, & Robertson, 1998)". (Glenberg 1998 original not opened; Springer paywall.)
- Frontiers in Psychology 2016, "Flexible Coordination of Stationary and Mobile Conversations with Gaze": https://www.frontiersin.org/articles/10.3389/fpsyg.2016.01582 — verbatim: "addressees gazing at speakers more often than the reverse (in one study, 75 and 40% of the time respectively; Argyle, 1975)".
- Kendrick & Holler 2017: https://eprints.whiterose.ac.uk/112376/1/Kendrick_Holler_2017_.pdf — verbatim: "whereas recipients tend to maintain gaze to speakers, speakers alternate their gaze towards and away from recipients as they speak".
- Bavelas, Coates & Johnson 2002, "Listener Responses as a Collaborative Process: The Role of Gaze": https://talkbank.org/ca/access/0docs/bavelas2002.pdf — verbatim: "at key points while speaking the speaker seeks a response by looking at the listener, creating a brief period of mutual gaze called here a gaze window. The listener was very likely to respond with 'mhm,' a nod, or other reaction during this period".
- Provine (laughter) via Deseret News 1997: https://www.deseret.com/1997/4/6/19305158/why-we-laugh/ — "Laughter almost never intrudes upon the phrase structure of speech."; "each note lasting about 75 milliseconds and separated by rests of 210 milliseconds"; "The average speaker ... laughs 46 percent more frequently than do those listening".
- Pinheiro et al. 2021, "Emotional authenticity modulates affective and social trait inferences from voices": https://pmc.ncbi.nlm.nih.gov/articles/PMC8558771 — genuine laughs show "higher and more variable fundamental frequency or pitch".
- Boiten, Frijda & Wientjes 1994, PubMed: https://pubmed.ncbi.nlm.nih.gov/7995774/ — verbatim: "the major dimensions are those of calm-excitement, relaxation-tenseness, and active versus passive coping."
- Vlemincx, Meulders & Luminet 2018, PubMed: https://pubmed.ncbi.nlm.nih.gov/28792624/ — verbatim: "Evidence supports the hypotheses that sighs both express and induce relief from stress."
- Tinwell et al. 2011 (full citation in section 2 of `craft-evidence-design-slop.md`) — also: "Raised eyebrows typically demonstrate the emotion surprise"; brow movements used as "batons".
- Ed Hooks' seven principles (blog transcription): https://adweaver.blogspot.com/2012/12/7-acting-principle-ed-hooks.html — "Thinking tends to lead to conclusions, and emotion tends to lead to action."; "We humans empathize only with emotion"; "Acting is doing; acting is also reacting"; "Your character should play an action until something happens to make him play a different action"; "Scenes begin in the middle not the beginning"; "A scene is negotiation". (Secondary source; book itself not opened.)
- Notes from an Ed Hooks class: https://honky-dory-trygve.blogspot.com/2009/08/fifty-two-quick-acting-notes-from-ed.html — "An action pursues a longer term objective. (Smile at the girl because you want to date her.)"; "A scene should have conflict, otherwise known as an obstacle."; "Yelling is a weak acting choice."; "A gesture need not be an illustration of the spoken word." (Student notes, secondary.)
- The exact phrase "action in pursuit of an objective while overcoming an obstacle": search snippets only, **unverified** as a Hooks quote.
- Uta Hagen's nine questions, Theatrefolk: https://theatrefolk.com/blog/uta-hagens-nine-questions — "Who am I?", "What time is it?", "Where am I?", "What surrounds me?", "What are the given circumstances?", "What are my relationships?", "What do I want?", "What is in my way?", "What do I do to get what I want?". HB Studio: https://www.hbstudio.org/hagen-institute/the-uta-approach/ — "Who am I? Where am I? What do I want? What stands in my way?"
- Sanford Meisner, Wikipedia: https://en.wikipedia.org/wiki/Sanford_Meisner — emphasis on "the reality of doing"; "live truthfully under imaginary circumstances."
- Official model guides: Veo 3.1 https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1 ; Kling 3.0 (fal) https://blog.fal.ai/kling-3-0-prompting-guide/ ; Seedance 2.0 https://docs.byteplus.com/en/docs/modelark/seedance-2-0-prompt-guide (JS page; text read from page source) ; Runway https://academy.runwayml.com/guides/prompting-guide ; Hedra Character-3 https://www.hedra.com/models/video/hedra/character-3 ; OmniHuman 1.5 https://www.hedra.com/models/video/bytedance/omnihuman-15 and https://dreamina.capcut.com/resource/dreamina-omnihuman
- **Unverified / not reached:** Walt Stanchfield on acting specifically (only drawing lessons opened); Runway Gen-4 References and Act-Two help pages (403).
