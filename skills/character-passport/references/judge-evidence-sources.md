# Sources for judge-evidence.md: URLs, quotes, key numbers

Detail file for `judge-evidence.md` (research date 2026-11-04). Every source below was opened. **[V]** = quote checked against the raw page text (curl + grep). **[T]** = quote from a page-reading tool; numbers are likely right but should be spot-checked before they go into a public text.

## Text LLM-judge biases

1. Zheng et al. 2023, *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena*. https://arxiv.org/html/2306.05685v4 [V]
   - "call a judge twice by swapping the order of two answers and only declare a win when an answer is preferred in both orders. If the results are inconsistent after swapping, we can call it a tie."
   - Consistency GPT-4 65.0%, Claude-v1 23.8%, GPT-3.5 46.2%. Repetitive-list failure 91.3% / 91.3% / 8.7%. "GPT-4 favors itself with a 10% higher win rate; Claude-v1 favors itself with a 25% higher win rate." GPT-4 vs humans 85% vs human-human 81%. Reference-guided math failure 70% → 15%.
2. Wang et al. 2023, *Large Language Models are not Fair Evaluators*. https://arxiv.org/abs/2305.17926 and https://arxiv.org/html/2305.17926v2 [T]
   - "Vicuna-13B could beat ChatGPT on 66 over 80 tested queries with ChatGPT as an evaluator."
   - Conflict rate GPT-4 46.3%, ChatGPT 82.5%. MEC+BPC GPT-4 52.7% → 62.5%. HITL (20% human) 73.8%.
3. Shi et al. 2024, *Judging the Judges: A Systematic Investigation of Position Bias*. https://arxiv.org/abs/2406.07791 [T]
   - "position bias is strongly affected by the quality gap between solutions."
   - 15 judges, >150,000 instances.
4. Panickssery et al. 2024, *LLM Evaluators Recognize and Favor Their Own Generations*. https://arxiv.org/abs/2404.13076 and https://arxiv.org/html/2404.13076v1 [T]
   - "GPT-4 is 73.5% accurate distinguishing itself from two other LLMs and humans"; "countermeasures such as authorship obfuscation should be incorporated into standard prompting practice."
   - Kendall τ 0.41.
5. Li et al. 2025, *Preference Leakage*. https://arxiv.org/abs/2502.01534 [T]
   - "harder to detect compared to previously identified biases."
   - 3 relatedness types (same model, inheritance, same family).
6. Liu et al. 2023, *G-Eval*. https://arxiv.org/abs/2303.16634 and https://arxiv.org/html/2303.16634v3 [T]
   - "One digit usually dominates the distribution of the scores, such as 3 for a 1-5 scale"; "always gives higher scores to GPT-3.5 summaries than human-written summaries."
   - Spearman 0.514. n=20, temperature 1.
7. Kim et al. 2023, *Prometheus*. https://arxiv.org/abs/2310.08491 [T]
   - "Pearson correlation of 0.897 with human evaluators when evaluating with 45 customized score rubrics."
   - GPT-4 0.882.
8. Verga et al. 2024, *Replacing Judges with Juries (PoLL)*. https://arxiv.org/abs/2404.18796 and https://arxiv.org/html/2404.18796v2 [T]
   - "exhibits less intra-model bias due to its composition of disjoint model families"; "GPT-4 is a relatively weak judge, exhibiting high variance with minor changes to the prompt."
   - κ NQ 0.763 vs 0.627. 7-8× cheaper.
9. Shankar et al. 2024, *Who Validates the Validators? (EvalGen)*. https://arxiv.org/abs/2404.12272 and https://arxiv.org/html/2404.12272v1 [T]
   - "users need criteria to grade outputs, but grading outputs helps users define criteria."
   - 9 practitioners.
10. Thakur et al. 2024, *Judging the Judges*. https://arxiv.org/abs/2406.12624 and https://arxiv.org/html/2406.12624v3 [T]
    - "judges with high percent agreement can still assign vastly different scores"; "a tendency toward leniency."
    - Scott's π 88 vs human 96.2. Up to 5 points off. 13 judges.
11. Stureborg et al. 2024, *LLMs are Inconsistent and Biased Evaluators*. https://arxiv.org/abs/2405.01724 [T]
    - "anchoring effects for multi-attribute judgments"; "skewed and biased distributions of ratings."
12. Li et al. 2025, *Evaluating Scoring Bias in LLM-as-a-Judge*. https://arxiv.org/html/2506.22316v3 [T]
    - "the higher the score of the reference answer, the better the scoring accuracy."
    - DeepSeek-V3 gave 5 to more than half of the pairs.
13. Ye et al. 2024, *Justice or Prejudice? (CALM)*. https://arxiv.org/abs/2410.02736 [T]
    - "we identify 12 key potential biases."
14. *The Silent Judge* 2025. https://arxiv.org/html/2509.26072v2 [T]
    - "the Cue Acknowledgment Rate (CAR) is exactly zero."
    - Expert cue +18%; Human vs LLM +16%; Gemini +22%.
15. *Quantifying Label-Induced Bias* 2025. https://arxiv.org/html/2508.21164v2 [T]
    - "Blind evaluation protocols where model identity is concealed should be standard practice."
    - Swings up to 50 pp.
16. Gu et al. 2024/2025, *A Survey on LLM-as-a-Judge*. https://arxiv.org/abs/2411.15594 [T]
    - "How can reliable LLM-as-a-Judge systems be built?"

## Multimodal judges and VLM failure modes

17. Chen et al. 2024, *MLLM-as-a-Judge* (ICML). https://arxiv.org/html/2402.04788v3 [V]
    - "GPT-4V achieved around 70% human agreement across all settings, excelling in the Pair Comparison task with 79.3% agreement"; "average gains of 0.6 and 0.75 points"; "LLaVA replicates this sequence in 88.2% of responses."
    - Scoring Pearson GPT-4V 0.490, Gemini 0.304.
18. *Judge Anything* 2025. https://arxiv.org/abs/2503.17489 [T]
    - "averaging only 53.37% in Pair Comparison setting and 30.05% in Score Evaluation setting" (generation tasks).
19. *MM-JudgeBias* 2026. https://arxiv.org/abs/2604.18164 [T]
    - "systematic modality neglect and asymmetric evaluation tendencies."
    - 26 MLLMs, 9 bias types.
20. Lee et al. 2025, *Fooling the LVLM Judges*. https://arxiv.org/html/2505.15249v2 [V]
    - "all tested LVLM judges exhibit vulnerability across all domains … visual biases persist under prompt-based mitigation strategies."
    - Up to +109.6%.
21. *When Vision-Language Models Judge Without Seeing* 2026. https://arxiv.org/abs/2604.17768 [T]
    - "VLM-as-a-Judge often pays limited attention to the image."
    - Bias reduced by up to 17%.
22. MJ-Bench 2024. https://arxiv.org/abs/2407.04842 [T]
    - "more accurate and stable feedback in natural language (Likert-scale) than numerical scales."
23. Zhang et al. 2025, *MLLMs Know Where to Look* (ICLR). https://arxiv.org/abs/2502.17422 and https://arxiv.org/html/2502.17422v1 [T]
    - Small-object accuracy drop: GPT-4o −7 pp, BLIP-2 −24 pp. Human crop: LLaVA-1.5 39.38% → 69.95%.
24. Kamath et al. 2023, *What's "up" with vision-language models?* https://arxiv.org/abs/2310.19785 [T]
    - "achieves 56% accuracy on our benchmarks vs. humans at 99%."
    - 18 models.
25. Rahmanzadehgervi et al. 2024, *Vision language models are blind*. https://arxiv.org/abs/2407.06581 [V]
    - "four state-of-the-art VLMs are only 58.07% accurate on average. Claude 3.5 Sonnet performs the best at 77.84%."
26. Tong et al. 2024, *Eyes Wide Shut? (MMVP)*. https://arxiv.org/abs/2401.06209 [T]
    - "including GPT-4V, struggle with straightforward questions across nine basic visual patterns."
27. Li et al. 2023, *POPE*. https://arxiv.org/abs/2305.10355 [T]
    - "they tend to generate objects that are inconsistent with the target images."
28. Anthropic, Claude vision docs. https://platform.claude.com/docs/en/build-with-claude/vision [V]
    - "might hallucinate or make mistakes when interpreting low-quality, rotated, or very small images under 200 pixels"; counts "approximate".
    - 1,568 px / 2,576 px long edge.
29. Google, Gemini video understanding. https://aistudio.google.com/docs/video-understanding [T]
    - "fast action sequences might lose detail due to the 1 FPS sampling rate."
    - About 66 tokens per frame (low resolution).
30. Lian et al. 2023, *GPT-4V with Emotion*. https://arxiv.org/abs/2312.04293 [T]
    - "cannot recognize micro-expressions that require specialized knowledge."
    - 21 datasets.
31. FaceXBench 2025. https://arxiv.org/abs/2501.10360 [T]
    - GPT-4o and Gemini "show significant room for improvement."
    - 5,000 questions, 14 tasks.

## Video judges and benchmarks

32. He et al. 2024, *VideoScore*. https://arxiv.org/abs/2406.15252 and https://arxiv.org/html/2406.15252v3 [V]
    - "these multimodal language models also achieve very low agreement with human raters."
    - GPT-4o 23.0, Gemini-1.5-Pro 16.9, VideoScore 77.1 Spearman.
33. Huang et al. 2023, *VBench*. https://arxiv.org/abs/2311.17982 and https://arxiv.org/html/2311.17982v1 [T]
    - "the video order within each pair is randomized."
    - 16 dimensions; DINO subject consistency.
34. Sun et al. 2024, *T2V-CompBench*. https://arxiv.org/abs/2407.14505 [T]
    - "consistent attribute binding, dynamic attribute binding, spatial relationships, motion binding, action binding, object interactions, and generative numeracy."
    - 1,400 prompts.
35. Han et al. 2025, *Video-Bench* (CVPR). https://arxiv.org/abs/2504.04907 and https://arxiv.org/html/2504.04907v1 [V]
    - "the model often assigns the same (typically average) score to all videos."
    - Few-shot +10.33%. α human-human 0.52, human-Video-Bench 0.50, human-GPT 0.41.
36. Liu & Zhang 2025, *Is Your Video Language Model a Reliable Judge?* (ICLR). https://arxiv.org/abs/2503.05977v1 [T]
    - "incorporating collective judgments from such a mixed pool does not necessarily improve the accuracy of the final evaluation."

## Question decomposition for text-to-image

37. Hu et al. 2023, *TIFA*. https://arxiv.org/abs/2303.11897 and https://arxiv.org/html/2303.11897v3 [T]
    - "counting, spatial relations, and composing multiple objects."
    - Spearman 59.7 vs CLIPScore 33.2. 4K prompts, 25K questions.
38. Cho et al. 2024, *Davidsonian Scene Graph*. https://arxiv.org/abs/2310.18235 and https://arxiv.org/html/2310.18235v4 [T]
    - "if the answer to a parent question is NO, all the answers to its child questions are counted as NO as well."
    - ρ 0.563. Text rendering VQA match 13.7-24.9%.
39. Lin et al. 2024, *VQAScore*. https://arxiv.org/abs/2404.01291 and https://arxiv.org/html/2404.01291v1 [T]
    - "LLaVA-1.5 biases towards answering 'Yes' to 80% of the questions should be answered with 'No'."
    - Winoground group 46.0 vs 7.8.
40. Wiles et al. 2024, *Gecko*. https://arxiv.org/abs/2404.16820 [T]
    - ">100K annotations"; a "QA-based auto-eval metric that is better correlated with human ratings."

## Objective metrics

41. Deng et al., *ArcFace*. https://arxiv.org/abs/1801.07698 [T]
    - "Additive Angular Margin Loss".
42. InsightFace python package. https://github.com/deepinsight/insightface/tree/master/python-package [T]
    - "The pretrained models provided with this library are for non-commercial research only."
43. fal, *AuraFace-v1*. https://huggingface.co/fal/AuraFace-v1 [T]
    - Apache 2.0, commercial use allowed. LFW 0.99650.
44. Guo et al. 2024, *PuLID*. https://arxiv.org/html/2404.16022v2 [T]
    - "ID embeddings extracted using CurricularFace".
    - PuLID 0.733, InstantID 0.725, PhotoMaker 0.271.
45. Ruiz et al. 2022, *DreamBooth*. https://arxiv.org/html/2208.12242v2 [T]
    - DINO "not trained to ignore differences between subjects of the same class".
    - Real images DINO 0.774. Human correlation DINO 0.32 vs CLIP-I 0.27.
46. Fu et al. 2023, *DreamSim*. https://arxiv.org/abs/2306.09344 [T]
    - "focuses heavily on foreground objects and semantic content while also being sensitive to color and layout."
47. py-feat `xgb_au` model card. https://huggingface.co/py-feat/xgb_au/blame/main/README.md [T]
    - Lists AU6 and AU12. MIT licence, with dataset terms on the fitted models.
48. OpenFace 3.0 (2025). https://arxiv.org/html/2506.02891v1 [T]
    - "freely available for research purposes".
    - AU F1 59% DISFA / 59% BP4D vs OpenFace 2.0 50% / 53%.
49. Girard et al., *Reconsidering the Duchenne Smile*. https://pmc.ncbi.nlm.nih.gov/articles/PMC7193529 [T]
    - "AU6 may just be an artifact of smile intensity rather than a reliable and unique indicator of genuine positive emotion."
    - 136 people, 751 smiles; 64% reduction.
50. Bain et al. 2023, *WhisperX*. https://arxiv.org/abs/2303.00747 [T]
    - "word-level timestamps", "forced phoneme alignment".
51. Yuan, Liberman & Cieri 2006, *Towards an Integrated Understanding of Speaking Rate in Conversation*. https://www.ldc.upenn.edu/sites/default/files/interspeech2006-towards-integrated-understanding.pdf [V]
    - "an overall average rate of 196 words per minute (WPM)".
    - Range 111-291; net 236 WPM.
52. Prajwal et al. 2020, *Wav2Lip*. https://arxiv.org/abs/2008.10010 [T]
    - "new, rigorous evaluation benchmarks and metrics to accurately measure lip synchronization."

## Practitioner guides and statistics

53. Hamel Husain, *LLM-as-a-Judge*. https://hamel.dev/blog/posts/llm-judge/ [V]
    - "report the judge's True Positive Rate and True Negative Rate separately. It took us only three iterations to achieve > 90% agreement."
54. Hamel Husain, *Evals FAQ*. https://hamel.dev/blog/posts/evals-faq/ [V]
    - "Label 100 to 200 examples for each failure mode"; "30 to 50 Pass examples and 30 to 50 Fail examples in both the dev and test sets"; "building a separate judge for each type of failure."
55. Hamel Husain, *Your AI Product Needs Evals*. https://hamel.dev/blog/posts/evals/ [T]
    - "track the correlation between model-based and human evaluation."
56. judgy (Hamel's evals course). https://github.com/ai-evals-course/judgy [T]
    - "θ̂ = (p_obs + TNR - 1) / (TPR + TNR - 1)"; "assumes … TPR + TNR > 1."
57. Eugene Yan, *Evaluating the Effectiveness of LLM-Evaluators*. https://eugeneyan.com/writing/llm-evaluators/ [V]
    - Pairwise is "more reliable—for subjective evals"; "where possible, I have my evaluators return binary outputs."
58. Anthropic, *Define success criteria and build evaluations*. https://platform.claude.com/docs/en/test-and-evaluate/develop-tests [V]
    - "Have detailed, clear rubrics"; "Encourage reasoning: Use a grader model with thinking on"; "Generally best practice to evaluate with a different model from the one used to generate the evaluated output."
59. OpenAI, *Evaluation best practices*. https://developers.openai.com/api/docs/guides/evaluation-best-practices [T]
    - "Use pairwise comparison or pass/fail for more reliability"; "Control for response lengths."
60. Google Vertex AI, *Gen AI evaluation overview*. https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/evaluation-overview [T]
    - "Rubrics are dynamically generated for each prompt, like unit tests."
61. Google Vertex AI, *PairwiseMetric*. https://docs.cloud.google.com/python/docs/reference/vertexai/latest/vertexai.evaluation.PairwiseMetric [T]
    - "compares two generative models' responses side-by-side."
62. Braintrust, *What is LLM-as-a-judge*. https://www.braintrust.dev/articles/what-is-llm-as-a-judge [T]
    - "Randomizing order across runs and comparing results in both directions."
63. Arize, *LLM-as-a-Judge*. https://arize.com/llm-as-a-judge/ [T]
    - "A perfect pass rate may reflect a strong application, an easy dataset, or an evaluator that misses failures."
64. Miller 2024, *Adding Error Bars to Evals*. https://arxiv.org/abs/2411.00640 and https://arxiv.org/html/2411.00640v1 [T]
    - "clustered standard errors can be over 3X larger than naive standard errors."
65. McHugh 2012, *Interrater reliability: the kappa statistic*. https://pmc.ncbi.nlm.nih.gov/articles/PMC3900052/ [T]
    - "any kappa below 0.60 indicates inadequate agreement."

## Ranking

66. Chiang et al. 2024, *Chatbot Arena*. https://arxiv.org/html/2403.04132v1 [T]
    - "the BT coefficients are better for the purpose of statistical estimation."
    - Random sampling needs 54% more data. Crowd-expert agreement 72-83%.
67. Boubdir et al. 2023, *Elo Uncovered*. https://arxiv.org/abs/2311.17295 and https://arxiv.org/html/2311.17295v1 [T]
    - "ideally with Nperm≥100".
68. Qin et al. 2023, *Pairwise Ranking Prompting*. https://arxiv.org/html/2306.17563v2 [T]
    - "for each pair of documents, we will inquire the LLM twice by swapping their order."
    - O(N²) / O(N log N) / O(N).
69. Liu et al. 2024, *PairS (Aligning with Human Judgement)*. https://arxiv.org/abs/2403.16950 [T]
    - "employs pairwise comparisons locally and efficiently ranks candidate texts globally."

Unverified items are listed in `judge-evidence.md` §6.
