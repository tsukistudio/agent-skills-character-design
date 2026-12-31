# Judge protocol in full: inputs, code gates, rubric, prompt, calibration, reporting

Detail file for `judge-evidence.md` (research date 2026-11-04); working protocol in `judge.md`. Items marked UNVERIFIED or "our choice" are not sourced findings.

## 1. What was wrong with test #1 (two blind VLMs, 1-10, one image per cell)

1. **A 1-10 holistic score** is the format with the worst agreement in the research (MLLM scoring Pearson 0.30-0.49; generation scoring 30%), and scores bunch on one value.
2. **One image per cell.** Seed variance is mixed up with method, so you cannot tell a good method from a lucky seed.
3. **Two judges** give no majority, and a disagreement cannot be resolved.
4. **No human calibration**, so we do not know the judges' TPR/TNR.
5. **A holistic score mixes criteria.** Hamel: one judge per failure mode.
6. **Small left/right details judged on a full frame** sit in the VLM's weakest zone (small objects, left/right).

## 2. Inputs and blinding (before any judging)

- **Reference sheet** per character:
  - front, 3/4 and profile face crops;
  - full-body costume;
  - prop shots;
  - a numbered **passport list**, where each item gives the detail, the side in *subject* terms, the location, the size and colour, plus a reference crop. Example: "P3: pale vertical scar about 1.5 cm, subject's LEFT side of chin (viewer's right when the subject faces camera)".
- **Shot card** per cell: shot size, beat note (intended emotion and intensity), script line, and the target WPM band.
- **Blinding:**
  1. Rename every take to a random ID.
  2. Strip EXIF/C2PA and filenames.
  3. Re-encode all takes to one format and resolution, and crop to the same aspect.
  4. No borders, captions or overlays.
  5. Never pass the generation prompt, model name, method name or seed.
  6. Keep the ID → method map outside the judging code.

## 3. Programmatic checks first (cheap, deterministic, they gate the VLM)

| ID | Check | Tool | Gate |
|---|---|---|---|
| G1 | Decodes; resolution, fps and duration as specified; no black or frozen frames | ffmpeg / ffprobe | fail = stop |
| G2 | Expected number of faces found; face box short side ≥ 256 px | face detector (InsightFace/AuraFace stack) | below threshold → identity and passport checks = `cannot_determine` (256 px is our choice, **UNVERIFIED**) |
| G3 | Identity cosine vs the reference set ≥ T_same. Video: median and 10th percentile over frames sampled at 2-4 fps | **AuraFace** (Apache 2.0) or a licensed ArcFace | T_same calibrated on our own same/different pairs (**UNVERIFIED** value) |
| G4 | Costume/prop similarity to the reference crops | DINO ViT-S/16 / DreamSim | drift alarm only |
| G5 | **Passport crops**: from 2D face landmarks, cut a fixed region per passport item on the **named side** and the **mirror side**; upscale so the short side is ≥ 512 px. If the source region is under about 64 px, set `cannot_determine` (not enough pixels) | landmarks + fixed region map | side decided in code, never by the VLM |
| G6 | Subject consistency across frames (VBench style) | DINO | flag morphing |
| G7 | AU traces: AU12 and AU6 intensity, AU variance during speech, blink count (AU45) | py-feat / OpenFace 3.0 (check licences) | flags only: "frozen face", "pegged at max", "smile without AU6". These are **heuristics (UNVERIFIED)**, used only as evidence for the judge or a human |
| G8 | Transcript WER vs script; WPM per line and net WPM; pause lengths | WhisperX | WPM outside the shot-card band ±15% → fail VO-1 (band is our choice) |
| G9 | Lip sync LSE-C / LSE-D | SyncNet | thresholds calibrated on real footage (**UNVERIFIED**) |

## 4. Rubric (each item binary, or anchored 0-2 / 3-way; all items also allow `cannot_determine`)

**A. Identity and passport (reference-guided; one call per item)**

- **ID-1 No contradicting features (binary).**
  - FAIL if, compared with the reference crops, the candidate face shows any of these: a different eye colour; a different eyebrow shape; a different nose bridge or tip shape; a different hairline or parting; a different face shape (jaw or chin); an apparent age gap of about 10 years or more; or different skin tone under similar light.
  - PASS otherwise. List each contradicting feature.
  - This is a **supplement** to G3, not a replacement.
- **PD-k Passport item k (binary).**
  - Input: reference crop of item k, candidate crop S (named side) and candidate crop M (mirror side), labelled only "CROP 1" and "CROP 2" in random order.
  - Ask: "Is [the detail, described in visual words] visible in CROP 1? In CROP 2?"
  - Code maps the answers back to sides. PASS = present on S and absent on M.
  - "Mirrored" = present on M only. Count it as a fail, as its own category.
  - Example: P3 scar. FAIL if the scar is missing, on the wrong side, the wrong shape (horizontal), or there are two scars.
- **PR-k Prop item k (binary).** Colour, shape, markings and logo placement match the reference crop. "Which hand" is decided by a pose model (**UNVERIFIED** tool choice), not by the VLM.
- Use DSG-style dependency: if "face visible" = NO, every child item = `cannot_determine` (not FAIL).

**B. Film-likeness and AI-slop tells (binary, one call each; give the crop for B1)**

- **B1 Anatomy.** FAIL: wrong finger count, fused or bent fingers, extra teeth, malformed ears, an asymmetric pupil shape.
- **B2 Skin.** FAIL: waxy or plastic surface, no pores or texture at a distance where they should show, airbrushed uniform sheen.
- **B3 Light logic.** FAIL: shadows or catchlights point to different sources; the face is lit with no plausible source in the scene; the rim light does not match.
- **B4 Text and graphics.** FAIL: any garbled or invented lettering. N/A if there is no text.
- **B5 Background coherence.** FAIL: objects merging or melting, straight lines bending, impossible architecture, repeated clone patterns.
- **B6 "AI gloss".** FAIL: over-sharpening or halos, oversaturation beyond the reference grade, a fully symmetric stock-ad composition when the shot card says otherwise. Anchor with the reference grade, because VLMs have aesthetic biases.
- **B7 Film-likeness (0-2, anchored with 3 reference frames from real films):**
  - **0** looks like an AI ad, stock photo or CG;
  - **1** a plausible photo but not cinema (flat or even light, video look, no lens character);
  - **2** could pass as a frame from a film (motivated light, natural grain, lens character, believable depth of field).
  - For *ranking* B7, use pairwise, not the 0-2 score.
- **B8 (video) Temporal.** FAIL: face, clothing or prop morphs; objects pop in or out; limbs pass through objects; flicker.

**C. Acting (video when possible; send a frame strip at 4-8 fps or raise the model's fps; include the G7 AU trace as text evidence)**

- **C1 Intended emotion reads (binary).** PASS if a viewer would name the beat note's emotion, or a close neighbour, from face and body. Example: beat "suppressed anger" → PASS: jaw set, lips pressed, a stare. FAIL: neutral or smiling.
- **C2 Genuine vs posed (0-2):**
  - **0** posed: a stock-photo grin, eyes not matching the mouth, held like a mask, aimed at the lens with no cause in the scene;
  - **1** plausible but stiff;
  - **2** spontaneous: eyes and mouth agree, slight asymmetry, the expression has a visible cause (a look or reaction), natural onset and offset.
  - AU6 is supporting evidence only (Girard: AU6 tracks smile intensity).
- **C3 Intensity calibration (3-way: UNDER / RIGHT / OVER)**, relative to the beat note and shot size, since close-ups need less.
  - OVER: mugging, brows or mouth at extremes, exaggerated nods.
  - UNDER: a dead face on an emotional line, lips moving while the rest of the face is static, no blinks.
- **C4 Timing (video, binary).** FAIL: the reaction snaps on or off, the expression starts before its trigger, or there are no blinks for more than about 10 s (the blink figure is **UNVERIFIED**; use the G7 count).
- **VO-1 Pace in band** is code (G8). **VO-2 Pace fits the emotion (binary)** goes only to an audio-capable judge or a human, and must be calibrated first.

## 5. Judge prompt (one criterion per call)

```
SYSTEM
You are a strict visual inspector for film production. You check ONE criterion.
You do not know how these images were made, and it does not matter.
Judge only what is visible. If the evidence is not visible or too small, answer
"cannot_determine" — do not guess.

USER (content order is fixed: reference first, candidate second)
[REFERENCE SHEET — character "C1"]
  <image: ref_front.png> <image: ref_34.png> <image: ref_detail_P3.png>
  Passport item P3: pale vertical scar, ~1.5 cm, on the chin.
[CANDIDATE take_7f3a]
  <image: CROP 1> <image: CROP 2>

CRITERION PD-P3
Question A: Is the scar described in P3 visible in CROP 1?
Question B: Is it visible in CROP 2?
Definitions: "visible" = a line of lighter or raised skin of roughly the
reference shape and orientation. Shadows, stubble or compression noise do not count.
Examples (from calibration set): <image: pass_example> PASS because ...
                                 <image: fail_example> FAIL because ...

Steps: 1) Describe what you see in each crop in 1-2 sentences.
2) Compare with the reference crop. 3) Answer.
Return ONLY JSON:
{"criterion":"PD-P3",
 "observation_crop1":"...", "observation_crop2":"...",
 "comparison":"...",
 "answer_crop1":"yes|no|cannot_determine",
 "answer_crop2":"yes|no|cannot_determine",
 "confidence":"low|medium|high"}
```

- The pairwise variant (B7, C2, ranking) asks for `"preference":"A|B|tie|both_fail"` after observations of both takes. It is always run twice with A and B swapped.
- If you group several binary B items in one call for cost, **shuffle their order** in every call. Multi-attribute anchoring is a measured bias.
- Turn thinking on (Anthropic tip) or keep the observation step. Keep critiques short, because a longer critique is not a better one.
- Where the API exposes token probabilities, record P(yes), as VQAScore and G-Eval do.

## 6. Randomisation and swaps

- New random IDs per run.
- Random order of takes across calls.
- Random crop label (CROP 1/2) per call.
- Reference always first.
- Pairwise in both orders: consistent → win; inconsistent → tie (0.5 each).
- Report **swap consistency** per judge as a health metric (target ≥ 0.8; our choice).

## 7. Judges: how many and which

- **Three judges from three families** (for example Anthropic Claude, Google Gemini, OpenAI GPT), all vision-capable, with pinned model versions.
- **Exclude or flag same-family judging.** If the take came from a Google model (e.g. Nano Banana or Veo), the Gemini judge's verdicts on it are flagged. Check per-family self-preference by comparing each judge's pass rate on its own family's takes against the other judges' rates.
- **Aggregation:**
  - binary → majority of 3;
  - 0-2 → median;
  - 3-way → majority, else "disputed";
  - two or more `cannot_determine` → `cannot_determine`;
  - 1-1-1 splits → human queue.
- **Calibrate each juror separately.** Drop any juror below the bar on a criterion. Mixed pools can be worse than the best single judge (Liu & Zhang 2025).
- Sample each judge k=3 times on borderline items and take the majority (handles sampling inconsistency).

## 8. Calibration against humans

1. **Rubric-shaping round.** Two people label 20-30 takes and edit the definitions. Then freeze and version the rubric (handles criteria drift).
2. **Labelled set per criterion.** Minimum 60 items, growing to Hamel's 100-200. Split 10-20% train (few-shot examples), 40-45% dev, 40-45% test, with ≥30 pass and ≥30 fail where possible. Seed fails on purpose: mirror-flip the scar, remove the ring, add a sixth finger. This gives enough negatives.
3. **Human ceiling.** Two raters label the same 40 items, then compute human-human κ. Do not expect the judge to beat it (video-quality α was only 0.52).
4. **Judge metrics on dev, then once on test:**
   - TPR (catches real failures) and TNR (passes good takes), with "positive = defect" as in Hamel's FAQ;
   - Cohen's κ vs the human consensus; weighted κ or Spearman for 0-2;
   - swap consistency; `cannot_determine` rate.
5. **Bar** (our choice, guided by Hamel's >90% and McHugh's κ ≥ 0.6): TPR ≥ 0.85, TNR ≥ 0.85, κ ≥ 0.6. Criteria that miss the bar go to humans or code. Expect C2/C3 (acting) and B7 to miss at first.
6. **Re-calibrate** on any change to the judge model, prompt or rubric.

## 9. Aggregation and reporting

- **Unit = cell** (character × shot × method). Use **≥ 3-4 seeds per cell** so seed variance is not read as a method effect.
- **Per method and criterion:** raw pass rate, then the **corrected** pass rate θ̂ = (p_obs + TNR − 1)/(TPR + TNR − 1) (Rogan-Gladen, as in judgy).
- **95% cluster-bootstrap CI.** Resample characters or scenes, not single images (clustered SEs can be over 3× naive), with about 2,000 resamples (our choice).
- **Method A vs B:** paired per-cell differences with a bootstrap CI. For pairwise data, fit Bradley-Terry with bootstrap CIs.
- **Agreement table:** judge-human κ per criterion; inter-judge Fleiss κ or Krippendorff α; swap consistency; tie rate; `cannot_determine` rate (reported, never counted as pass).
- **Power, rough arithmetic (not from a source).** To tell a 50% from a 65% pass rate (unpaired, α=0.05, power 0.8) you need about 170 cells per arm. Pairing by cell reduces this. A 1-image-per-cell test cannot detect differences of that size.
- Keep each verdict's JSON so humans can audit disagreements.

## 10. What NOT to ask a VLM

1. **Tiny details on a full frame.** Always crop and upscale. Below about 64 px of source detail the answer is `cannot_determine` (Claude: images under 200 px are error-prone; small-object accuracy drops 7-24 pp).
2. **Left vs right.** Decide the side in code from landmarks. The VLM only says "present / absent" in an unlabelled crop. What'sUp: 56% vs 99% for humans.
3. **"Same person?"** Use the face embedding (G3). The VLM may only list contradicting features (ID-1). Claude's docs say it will not identify people.
4. **Counting** fingers, teeth or buttons on a full frame. Use a crop or keypoints (BlindTest 58%).
5. **One holistic 1-10 "quality" score**, or ranking many takes in one prompt. Bunching, anchoring and list-order effects are all measured. Use binary items and pairwise instead.
6. **Genuine vs posed from one still**, or acting judged at 1 fps. Send frames at a higher rate plus AU evidence, and calibrate. GPT-4V fails on micro-expressions.
7. **Voice pace "by ear".** Measure WPM (G8).
8. **Anything that reveals provenance** (model, method or prompt names, filenames, captions in the image). Provenance cues shift verdicts by up to 18-50 points, and the judge never admits it (CAR = 0).
9. **Judging takes made by the judge's own model family** without flagging it.
10. **Trusting "ignore brightness/filters" instructions.** Visual biases survive prompt mitigation. Normalise the inputs instead.
