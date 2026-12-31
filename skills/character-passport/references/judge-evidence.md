# Evidence for judge.md: judge biases, metrics, protocol

Research date: 2026-11-04. Every source cited was opened (URLs/quotes in the sources detail file). **[V]** = quote checked against raw page text (curl + grep). **[T]** = quote from a page-reading tool; spot-check [T] numbers before public use. **UNVERIFIED** = not confirmed in a source; "our choice" thresholds are ours, not findings.

## Headline findings

- Holistic 1-10 vision scores are the weakest setup; MLLM judges agree with people far better picking the better of two: GPT-4V 79.3% on pairs, 0.490 Pearson scoring. Judging *generated* content in 2025: 53.37% pairs, 30.05% scores.
- Vision models are weak on passport details: small objects −7 to −24 points, crop takes LLaVA 39% → 70%, left/right 56% vs 99% humans, counting/overlap 58%, Claude warns under 200 px and on approximate counting/spatial output.
- **Protocol in one line:** code checks first (identity embedding, landmark side crops, AU traces, WPM, lip sync); then 3 blind judges from different families, one binary/0-2 question each, reference first, crop given; observation before verdict in JSON, "cannot_determine" allowed; pairwise both orders, disagreement = tie; calibrate on 60-200 human labels/criterion (TPR/TNR, kappa); correct pass rates for judge error with cluster-bootstrap CIs. Full protocol: detail file; working version: `judge.md`.

## 1. LLM-judge biases and their size

| Bias | Measured size | Source | Fix that worked |
|---|---|---|---|
| **Position** (pairwise slot) | Verdict unchanged after swapping: GPT-4 **65.0%**, GPT-3.5 **46.2%**, Claude-v1 **23.8%**; Claude-v1 favoured the first slot **75.0%** [V] | Zheng et al. 2023 | Both orders; win only if they agree, else tie [V]. 3 few-shot examples: GPT-4 consistency 65.0% → 77.5% [T] |
| Position (order flips outcome) | ChatGPT as judge: Vicuna-13B "could beat ChatGPT on 66 over 80 tested queries" by reordering; conflict after swap GPT-4 **46.3%**, ChatGPT **82.5%** [T] | Wang et al. 2023 | Multiple Evidence Calibration (critique before score) + Balanced Position Calibration (average both orders): 52.7% → 62.5% vs humans; hardest 20% to humans 73.8% vs 71.7% avg human [T] |
| Position (cause) | 15 judges, >150,000 instances; "position bias is strongly affected by the quality gap between solutions" [T] | Shi et al. 2024 | Expect flips on near-equal takes |
| **Verbosity** | "Repetitive list" attack (same content, longer) failure: Claude-v1 **91.3%**, GPT-3.5 **91.3%**, GPT-4 **8.7%** [V]; multimodal: longer same-meaning answers GPT-4V **+0.6**, Gemini **+0.75** points [V] | Zheng 2023; Chen et al. 2024 | Control length; image equivalent: more in frame, longer critique |
| **Self-preference** | GPT-4 **+10%**, Claude-v1 **+25%** win rate for itself [V]; GPT-4 recognises its own outputs **73.5%**; Kendall τ = 0.41 between recognising and preferring itself (GPT-3.5, XSUM) [T] | Zheng 2023; Panickssery et al. 2024 | Authorship obfuscation; judges from other families |
| Preference leakage | Judge favours a generator that is the same model, a fine-tune, or same family; "harder to detect" [T] | Li et al. 2025 | No judge from the generator's family, or measure per family |
| LLM-text preference | G-Eval-4 "always gives higher scores to GPT-3.5 summaries than human-written summaries, even when human judges prefer human-written" [T] | Liu et al. 2023 | — |
| **Label / provenance** | "Expert" label **+18%** verdict shift (GPT-4o, ELI5), Human vs LLM **+16%** (LitBench), Gemini-2.5-Flash **+22%**; "Cue Acknowledgment Rate (CAR) is exactly zero" [T]. Model-name labels: preference swings up to **50 points**, up to 12 pp on point ratings [T] | *The Silent Judge* 2025; *Label-induced bias* 2025 | Strict blinding: random IDs, no names/metadata. Rationale will **not** reveal it |
| **Score anchoring / bunching** | "One digit usually dominates", e.g. 3 on a 1-5 scale [T]; DeepSeek-V3 gave 5 to "more than half" of pairs [T]; rubric order, score labels (1-5 vs A-E vs i-v) and a reference answer's score all shift results [T]. Video: "the same (typically average) score to all videos" [V]; showing reference takes raised correlation with humans **10.33%** [V]. Natural-language Likert beats numerical scales for VLM judges [T] | G-Eval 2023; Li et al. 2025; Stureborg et al. 2024; Video-Bench 2025; MJ-Bench 2024 | Binary/anchored 0-2 word labels, not 1-10; full-mark reference; G-Eval Σ p(s)·s, n=20, temp 1 |
| **Leniency** | Best judges Scott's π 88 vs 96.2 human-human; >90% raw agreement can still be >10 points off the total; "true negatives drop off quickly as judge quality decreases"; up to 5 points from human scores [T] | Thakur et al. 2024 | Report TNR (does it catch failures?) and kappa, never raw agreement alone |
| Yes-bias (VQA) | LLaVA-1.5 answers "Yes" to **80%** of questions whose answer should be "No" [T] | Lin et al. 2024 | Ask about absence too (control questions); allow "cannot_determine" |
| **Batch ranking** | Worst setting: GPT-4V normalised Levenshtein 0.361; LLaVA copies the "ABCD" prompt order in **88.2%** [V]; listwise reranking "highly sensitive to input ordering" [T] | Chen et al. 2024; Qin et al. 2023 | Never rank N takes in one prompt; pairwise |
| Prompt sensitivity | GPT-4 "relatively weak judge, exhibiting high variance with minor changes to the prompt"; kappa 0.627 → 0.725 from a prompt tweak [T] | Verga et al. 2024 | Freeze and version the prompt; re-calibrate after any change |
| **Jury vs single judge** | PoLL (Command R + Haiku + GPT-3.5) Cohen's κ vs humans: NQ **0.763** vs GPT-4 0.627, TriviaQA 0.906 vs 0.841, HotpotQA 0.867 vs 0.830; "seven to eight times less expensive" [T]. But for video, a mixed pool "does not necessarily improve the accuracy" [T] | Verga et al. 2024; Liu & Zhang 2025 | Jury from different families; calibrate each juror first, drop weak ones |
| Rubric + reference | Prometheus 13B with custom rubrics Pearson **0.897** with humans vs GPT-4 0.882 (45 rubrics) [T]; reference-guided math grading cut failure **70% → 15%** [V] | Kim et al. 2023; Zheng 2023 | Rubric per criterion; reference (our character sheet) first |
| Criteria drift | 9 practitioners: "it is impossible to completely determine evaluation criteria prior to human judging of LLM outputs" [T] | Shankar et al. 2024 | Label 20-30 outputs before freezing the rubric, then freeze and version it |
| Human ceiling | GPT-4 vs humans 85% vs human-human 81% (MT-Bench, no ties) [V]; on video quality humans agree only at Krippendorff α 0.52 [V] | Zheng 2023; Video-Bench 2025 | Measure our own human-human ceiling |

Surveys: Gu et al. (2411.15594, v5 March 2025) consistency/bias/scenario; Ye et al. 2024 CALM, 12 biases (authority, bandwagon, position, verbosity, self-enhancement, sentiment…); MM-JudgeBias 2026, nine bias types over 26 MLLMs, "systematic modality neglect".

## 2. Vision-model judges

### 2.1 Agreement with people, by format

- **Chen et al. 2024, MLLM-as-a-Judge (ICML):** pairwise best — GPT-4V ~0.8 accuracy (no ties), 79.3% human agreement [V]; scoring weak — Pearson GPT-4V **0.490**, Gemini **0.304** [V]; batch ranking worst; "Multi-steps CoT Do Not Enhance Performance" [V]; "proficiency … in pair comparison tasks, they require further improvement in score evaluation and batch ranking" [T].
- **Judge Anything 2025** (GPT-4o, Gemini 2.0-Flash): judging *generation* 53.37% pairs / 30.05% scores; understanding 66.55% / 42.79% [T]. Ours is generation, the harder case.
- **VideoScore 2024:** zero-shot Spearman with human ratings GPT-4o **23.0**, Gemini-1.5-Pro **16.9**, fine-tuned scorer **77.1** [V].
- **Video-Bench (CVPR 2025):** chain-of-query (describe → dimension questions → answer → score) + few-shot scoring; Spearman 0.70-0.75 on most dimensions, **0.402** temporal consistency [T]; α human-human 0.52, human-Video-Bench 0.50, human-single GPT 0.41 [V].
- **Liu & Zhang 2025 (ICLR):** better video understanding "alone is insufficient to make VLM judges more reliable" [T].

### 2.2 Image failure modes that hit our checklist

| Failure mode | Evidence | For us |
|---|---|---|
| **Small details** | Medium→small accuracy: BLIP-2 −24 pp, InstructBLIP −23, Qwen-VL −12, LLaVA-1.5 −11, GPT-4o −7. Human-style crop: LLaVA-1.5 **39.38% → 69.95%**, BLIP-2 12.13% → 55.76% [T] (Zhang et al. 2025) | Crop and enlarge passport details (scar, mole, ring) before judging |
| **Left/right, spatial** | 18 VLMs; BLIP-VQAv2 **56%** on What'sUp vs **99%** humans; struggles "right"/"left", "on"/"under" [T] (Kamath et al. 2023) | Side in code (landmarks); ask only "present in this crop?" |
| **Counting, overlap** | Four frontier VLMs **58.07%** average, Claude 3.5 Sonnet best 77.84%; struggle when shapes overlap or are close [V] (Rahmanzadehgervi et al. 2024) | Fingers, teeth, buttons: crop or hand keypoints |
| **CLIP-blind pairs** | GPT-4V struggles "with straightforward questions across nine basic visual patterns" [T] (Tong et al. 2024, MMVP) | Embedding-similar images can differ in orientation, state, side |
| **Claude vendor limits** | "might hallucinate or make mistakes when interpreting low-quality, rotated, or very small images under 200 pixels"; counting and spatial output "approximate"; downscales to 1,568 px long edge, Claude 4.7+ to 2,576 px [V] | Crops ≥200 px short side; crop instead of sending a 4K frame |
| **Gemini video limits** | Default **1 fps**; "fast action sequences might lose detail due to the 1 FPS sampling rate"; ~66 tokens/frame at low media resolution [T] | 1 fps misses blinks and micro-timing; raise fps or send frame strips |
| **Hallucination** | LVLMs "tend to generate objects that are inconsistent with the target images", esp. frequent/co-occurring [T] (POPE) | Observation before verdict; absence questions |
| **Visual tricks** | "all tested LVLM judges exhibit vulnerability across all domains, consistently inflating scores for manipulated images … pairwise evaluations are similarly susceptible … visual biases persist under prompt-based mitigation strategies" [V]; up to **+109.6%** (LLaVA-1.5-13B, Animal domain) [V] | Normalise takes identically (size/brightness/gamma; no borders, overlays, bounding boxes, captions). Prompt warnings don't fix it |
| **Aesthetic preference** | Reward models "penalize anti-aesthetic images even when they perfectly match explicit user prompts" [T, partly UNVERIFIED] | "Film-like" ≠ "pretty"; anchor with real film frames |
| **Judging without looking** | VLM judges "often pays limited attention to the image … blindly favor the more informative answer" [T] (2026) | Describe the specific region before deciding; keep critiques short |
| **MLLM self-preference** | "GPT-4V exhibits a slight degree of Egocentricity" [V] | Judges from other families than the generator |
| **Faces, emotions** | GPT-4V "cannot recognize micro-expressions that require specialized knowledge" [T] (Lian et al. 2023, 21 datasets); FaceXBench: GPT-4o and Gemini 1.5 Pro "show significant room for improvement" over 14 face tasks [T] | "Genuine vs posed" from one still is low-reliability; video + AU evidence + human calibration |

### 2.3 Question decomposition (atomic yes/no questions)

LLM-written yes/no questions answered by a VQA model — closest analogue to our passport checklist.

- **TIFA (Hu et al. 2023):** LLM QA pairs filtered by UnifiedQA (keep if Ai=Aimc and word F1 >0.7) [T]; 4,000 prompts, 25,000 questions, 12 categories; Spearman **59.7** (mPLUG) vs CLIPScore **33.2**, human α 0.67 [T]; worst on counting, spatial relations, multi-object composition.
- **DSG (Cho et al. 2024):** atomic questions in dependency graphs — parent NO ⇒ children NO; precision 92.2% / recall 100%, atomicity 96.5% vs TIFA 78.5%; VQA-human match 82-84% entities, **13.7-24.9%** text, ~67% counting, <25% style; ρ **0.563** [T]. Lesson: parent → child passport questions ("face visible?" → "chin visible?" → "scar in crop?").
- **VQAScore (Lin et al. 2024):** P("Yes") to "Does this figure show '{text}'?"; Winoground **46.0** vs CLIPScore **7.8** [T]; GenAI-Bench 1,600 prompts, >15,000 ratings; drawbacks: nonsensical QA pairs, yes-bias [T]. Use P(yes); add negative controls.
- **Gecko (Wiles et al. 2024):** >100K annotations, 4 templates, 4 models; "best model" changes with template/metric [T]. Fix the labelling template before comparing methods.

### 2.4 Video benchmarks to borrow

- **VBench** (16 dimensions) [T]: subject consistency = DINO cosine per frame vs first and previous frame; background CLIP; dynamic degree RAFT flow; human pairwise order randomized. Cheap in-clip drift checks.
- **T2V-CompBench:** 1,400 prompts, 7 composition categories, MLLM/detection/tracking metrics vs humans [T] — detection/tracking for "prop still in hand".
- **VideoScore:** 5 aspects on 1-4 (visual quality, temporal consistency, dynamic degree, text alignment, factual consistency) [V]; fine-tuned >> prompted. **Video-Bench:** chain-of-query + few-shot (§2.1).

## 3. Objective metrics to pair with the judge

| Signal | Tool | Tells you | Limits |
|---|---|---|---|
| **Face identity** | ArcFace-family cosine (InsightFace `normed_embedding`); InsightFace pretrained models "for non-commercial research only" [T]. **AuraFace-v1** (fal): ArcFace-style ResNet100, **Apache 2.0**, drop-in for InsightFace FaceAnalysis, LFW 0.9965 [T] | Same person per still/frame (median + 10th percentile across frames) | No universal threshold; backbone-dependent (PuLID 0.733 / InstantID 0.725 / PhotoMaker 0.271, CurricularFace [T]). Calibrate on our own same/different pairs; any fixed value transferring is **UNVERIFIED**. Robust to small marks by design — will **not** catch a missing scar |
| **Costume/prop fidelity** | DINO ViT-S/16 cosine; DreamSim | DINO is "not trained to ignore differences between subjects of the same class" unlike CLIP-I; real-vs-real DINO 0.774 [T] | Weak correlation with human preference: DINO 0.32, CLIP-I 0.27 [T]. Gate/drift alarm only |
| **In-clip drift** | VBench subject consistency (DINO frame-to-frame) | Morphing, flicker | Does not say *which* detail changed |
| **Prompt alignment** | VQAScore (CLIP-FlanT5) over CLIPScore | Composition | CLIPScore "bag of words": cannot tell "horse eating grass" from "grass eating horse" [T]; CLIP-blind pairs (MMVP) |
| **Action units** | py-feat `xgb_au` (AU1-AU43 incl. **AU6, AU12**; code MIT, fitted models carry dataset terms) [T]; OpenFace 3.0 AU F1 **59%** DISFA / **59%** BP4D vs OpenFace 2.0 50% / 53%, "freely available for research purposes" [T] | AU12/AU6 intensity over time, blinks (AU45), face movement while speaking | **AU6+AU12 is not proof of a genuine smile:** Girard et al. (136 people, 751 smiles) "AU6 may just be an artifact of smile intensity"; controlling AU12 cut the AU6-amusement link 64% [T]. F1 ~0.6 = noisy per frame; accuracy on generated faces **UNVERIFIED** |
| **Voice pace** | WhisperX word timestamps (forced phoneme alignment) [T] → WPM, pause lengths | Objective pace | Switchboard reference (2,438 calls): average **196 WPM** (111-291), net without silences **236 WPM** (158-312) [V]. Acted lines differ — target band per script, not from this corpus |
| **Lip sync** | SyncNet LSE-C / LSE-D (from Wav2Lip) [T] | Mouth-audio offset | "Good" thresholds **UNVERIFIED**; calibrate on our own real footage |

## 4. Practitioner recipe

- **Hamel Husain, Critique Shadowing** [V]: one domain expert gives **binary pass/fail with a written critique**; critiques become few-shot examples; "report the judge's True Positive Rate and True Negative Rate separately"; three iterations to >90% agreement; "I hate off the shelf metrics … They tend to lead people astray."
- **Hamel, Evals FAQ** [V]: binary labels force clearer thinking; "Label 100 to 200 examples for each failure mode"; split train 10-20%, dev 40-45%, test 40-45%, with 30-50 pass and 30-50 fail in both dev and test; a separate judge per failure type. His **judgy** library: corrected pass rate θ̂ = (p_obs + TNR − 1)/(TPR + TNR − 1) + bootstrap CI, needs TPR + TNR > 1 [T]. Three eval levels: unit tests → human/model eval → A/B; track model-vs-human correlation [T].
- **Eugene Yan** [V]: pairwise for subjective evals, direct scoring for objective checks, binary outputs where possible, Cohen's κ.
- **Anthropic docs** [V]: fastest reliable method first — code → LLM ("Test to ensure reliability first, then scale") → human ("Avoid if possible"); detailed rubrics; empirical "correct"/"incorrect"; reasoning/thinking grader; judge with a different model than the generator.
- **OpenAI** [T]: pairwise / single-answer / reference-guided; pairwise or pass/fail for reliability; control response lengths; reasoning before scoring; validate against human labels before scaling.
- **Google Vertex AI** [T]: adaptive pass/fail rubrics generated per prompt, "like unit tests" (our analogue: per character sheet and per shot); PairwiseMetric CANDIDATE / BASELINE / TIE + explanation and win rates.
- **Braintrust** [T]: calibrate on human labels; randomize order and compare both directions; ongoing human spot checks. **Arize** [T]: binary outputs more stable; explanation before the label; precision/recall for failure detection — a perfect pass rate may mean the evaluator misses failures.
- **Miller 2024, *Adding Error Bars to Evals*** [T]: cluster SEs for grouped items ("over 3X larger than naive"); paired per-item differences; resample answers; power analysis.
- **Kappa (McHugh 2012)** [T]: below 0.60 inadequate; Cohen 0.61-0.80 "substantial", 0.81+ "almost perfect".
- **Temperature:** G-Eval sampled GPT-4 20× at temperature 1; Stureborg et al. report poor cross-sample agreement. "Use temperature 0" appears in **none of the official guides opened (UNVERIFIED)**; thinking modes may not allow it (**UNVERIFIED**). Safer: k=3 majority, or P(yes).

## 5. Ranking many takes

- **Bradley-Terry over online Elo:** Arena moved because "the BT coefficients are better for the purpose of statistical estimation" [T]; bootstrap/sandwich CIs; active sampling — random needed **54% more data** for 0.2 win-matrix precision [T]; "tie" and "both are bad" options; crowd vs expert agreement 72-83%.
- **Elo is fragile** (Boubdir et al. 2023) [T]: depends on match order and K ("Nperm≥100" orderings); unstable at win probability ≈0.5, where near-equal takes sit.
- **Comparison counts** (PRP, Qin et al. 2023) [T]: all pairs O(N²), sort with pairwise comparator O(N log N), sliding window O(N) top-K only; both orders per pair, inconsistent = "0.5" each. **PairS** (Liu et al. 2024) [T]: pairwise + uncertainty-guided merge-sort beats direct scoring.
- **Our arithmetic (not sourced):** round robin both orders = N(N−1) calls/judge/criterion (N=4 → 12, 6 → 30, 8 → 56); sort tournament ≈ N·log₂N pairs ×2 (N=16 → ~128 vs 240). 4-8 takes/cell: round robin then BT; more: Swiss/sorting, BT, extra comparisons near the top.
- **Ties:** explicit "tie / both fail"; order flip = tie (0.5 each); report tie rate.

## 6. Unverified items

Face-size gate 256 px and 64 px minimum detail (protocol G2/G5); any fixed ArcFace/AuraFace threshold; SyncNet LSE thresholds; AU over/under-acting heuristics, blink-rate rule, AU accuracy on generated faces; pose-model "which hand" checks; "temperature 0" as official advice and thinking-mode temperature control; the aesthetic-penalty quote (§2.2); comparison/power arithmetic (§5, protocol file); acceptance bars (TPR/TNR ≥0.85, κ ≥0.6, swap consistency ≥0.8 — our choices, informed by Hamel and McHugh).

## Detail Files

- `references/judge-evidence-protocol.md` — full protocol: test #1 flaws, inputs/blinding, gates G1-G9, A/B/C/VO rubric, judge prompt, randomisation, panel/aggregation, calibration, reporting/power, what not to ask a VLM. Open with `muse.read` when building/changing the pipeline, rubric, prompt or calibration set.
- `references/judge-evidence-sources.md` — all 69 sources: URL, quote, key number, [V]/[T] status. Open with `muse.read` to cite, verify or re-check any number above.
