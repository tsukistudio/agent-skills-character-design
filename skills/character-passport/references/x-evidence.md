# Techniques from X, by topic

Collected 2026-11-03 for character-passport. Each technique is stated once, with its author; verbatim quotes,
links, dates and metrics are in the detail files below (quotes machine-checked against the X API text, counts
from the API at collection). Read as evidence, not rules, and weigh the author (`people.md`): @rewind02's steps
are unverified, @OlatundeAI uses comment gates, several authors are paid partners of tools they praise.
Disagreements the detail preserves: full six-view sheet vs one face and 2–3 cropped panels vs two references
and no sheet; native voices consistent from fixed references vs drift without locked audio; essay-length scene
prompts vs model makers' shorter-prompt guidance. Working resolution: big board as design lock, few clean
references fed to the video model, voice audio locked for long form, sheet templates tested before trusting.

## Character passport (one paragraph pasted word for word into every prompt)

- Have an LLM write a face-spec table (shape, eyes, hair, skin), paste it into every image prompt, and say: resemble no real person. (@wanerfu)
- Open the sheet with a profile block: name, role, age, height, build, personality, distinctive traits, signature colours. (@OlatundeAI)
- No abstract adjectives: break the base image into concrete descriptors (bone structure, skin, features) and reuse them as the anchor. (@94vanAI)
- Seed with a specific life history (job, past, who they serve), not a look; visual details follow. (@aimikoda)
- Describe posture and hands, not just face, so they read as someone who lives a life. (@aimikoda)
- Description and voice line identical across takes; only performance text changes. (@heavypulp)
- Print name and key traits on the sheet: Seedance reads and uses them even if the prompt omits them. (@aimikoda)
- Write heights on the sheet; if scale still slips, say in the prompt who is bigger (accuracy drops at 3+ characters). (@yachimat_manga)
- Keep bible, references, prompts, takes and sheets in one store/project context, reused without re-explaining; let an agent write every prompt to the same house rules. (@CharlieDFilm, @invideoOfficial)
- Order of work: multi-angle look test, then lock face, hair, costume and posture, then key frames, then video. (@MinLiBuilds)

## Turnaround and reference sheet

- Six-view turnaround: full-body and close-up front/side/back, plain light grey, even light. (@simonecanciello)
- One visible face only on the video sheet (remove heads from full-body views), or the model cannot tell which identity to lock. (@AI__TSUBAKI)
- Separate face sheet of close-up head shots; small faces on dense sheets drift in video. (@meAsifAi)
- Big board is the design lock; feed the video model 2–3 cropped panels as separate references. (@meAsifAi)
- Clean sheets: identity, expressions, head angles, performance cues; no decorative clutter. (@aimikoda)
- Tell the video model: panels are separate shots, do not animate the sheet. (@aimikoda)
- Expressions, head angles and performance cues on the sheet improve acting, not just identity. (@aimikoda)
- Settle visual language, wardrobe and environment first; build the sheet from a comp of character, environment and style, already in the film's look. (@CuriousRefuge)
- Convert into the film's medium with one sheet-prompt line: 'visual medium: ...'. (@aimikoda)
- Give a turnaround layout as a second image; ask the model to extract the character into that format. (@ProperPrompter)
- Head views with and without accessories, so the face is learned separately from props. (@GeekCatX)
- Flow: front and back views as ingredients so turns stay on-model; base image full-body with clothing and surroundings. (@FlowbyGoogle)
- H3 sheet node: layout guide off (skews proportions); 5–7 core views, not all 13. (@servasyy_ai)
- If Seedance's face filter rejects a clean sheet, overlay a grid on the faces. (@mitte_ai)
- Sheet: plain grey background (not white), no clutter, front, back, face close-up. (@AI__TSUBAKI, @nrqa__)
- When the face changes between frames, check face size first and add a sheet with larger faces. (@OlatundeAI)
- Screen test shows drift? Add close-up detail shots (e.g. clothing) to the sheet before shooting. (@godswayfoundinc)

## Expressions and acting that read as real

*Expression sets:*

- Expression row on the sheet: eight (neutral, happy, angry, sad, surprised, worried, confident, determined) or five for realistic sheets (neutral, natural smile, serious, surprised, troubled). (@OlatundeAI, @sinvlo233)
- Full set per character — three views, 8 expressions, costume/accessory details — stops them turning into someone else. (@ScarletKc)
- An expression sheet must do a job (show the range the scenes need), not just look like a sheet. (@FoldableHuman)

*Directing the performance:*

- Write the body, not the label: what the jaw, eyes, mouth and hands do. (@heavypulp)
- Replace 'angry' with held behaviour: teeth clenched the whole clip, jaw locked, mouth a trap words escape through. (@heavypulp)
- Decide if body agrees or disagrees with feeling; mismatch is acting. (@RobertAnim8er)
- Base movement on observed people: breathing, sitting, weight shifts, unconscious gestures. (@RobertAnim8er)
- For a hard look, the head turns first and the eyes follow. (@JulesMurot)
- Break long lines into short ones with written pauses; put small body actions (sniffle, breath) between lines as punctuation — her biggest improvement — and give each line an anchor gesture. (@second_bassoon)
- Don't cram six lines into one 30 s generation; split so characters can react and think. (@second_bassoon)
- Long, detailed scene prompts beat short ones for performance (against ByteDance's docs). (@second_bassoon)
- After characters and setting, add a story brief: where they are in life, what just happened, how they feel. (@second_bassoon)
- Prompt the pause before speaking: sigh, nervous hands, eyes drifting off camera, small shrug, hand moving before the words. (@CuriousRefuge, @DavidRunsAds)
- Ask for the imperfect take (pause, glance away and back); models default to a perfect read. (@Auradesigner1)
- Small human beat before the first line: look, decide, then speak. (@Auradesigner1)
- Direct close-ups with FACS Action Unit codes, not emotion words — forced smiles, mixed emotions, micro-performance. (@aimikoda)
- Describe emotion as valence (pleasant/unpleasant) and arousal (calm/activated) changing over the shot; layer valence-arousal for overall state, FACS for face muscles. (@aimikoda)
- Ask for restrained acting and real silence between lines. (@aimikoda)
- Describe body movement with Laban terms: weight, time, space, flow. (@aimikoda)
- Write pauses, looks, hesitation, interruptions, gestures and emotional shifts in, and leave room for them; let 30 s shots breathe. (@CharaspowerAI, @Uncanny_Harry)
- When both speak in one take, declare both voices at the top and give strict, non-overlapping turns. (@heavypulp)
- Same physical action, word for word, in both camera angles' prompts, so the cut matches. (@heavypulp)
- Watch for default smiles in serious beats; prompt them out. (@nrqa__)
- Teeth and over-big expressions break realism even when lip sync works. (@Salmaaboukarr)
- Unprompted micro-expressions in extreme close-ups: review like an actor's choices. (@higgsfield_ai)
- Performance is made in the edit: hold on faces, space between lines. (@Diesol)
- Acting scenes: quiet camera, breathing handheld, nothing that announces itself. (@buraktuyan)
- Camera shake scales with zoom. (@RobertAnim8er)
- Treat dialogue delivery as a separate problem from camera and blocking. (@reidhannaford)

*Model notes from people who test side by side:*

- Pick model per job: visuals vs acting strengths differ. (@maxescu)
- Timestamped beats; story to an LLM for structure first. (@venturetwins)
- Performance capture adapts props to actor: not held, not held by character. (@TheoMediaAI)

*Performance capture (act it yourself):*

- Act it yourself and drive the character (video-to-video plus voice-to-voice); phone footage is enough for motion and lip sync. (@fabianstelzer, @HalimAlrasihi)
- Record yourself performing, then transfer performance, movement and audio onto the character image. (@Uncanny_Harry)
- Performance transfer interprets, not copies, your acting. (@Uncanny_Harry)
- Give H3 a reference video for mannerisms and a reference audio, then add emotion tags. (@AIWarper)
- Depth-map transfer: body movement only, loses subtle facial acting. (@CuriousRefuge)
- Speech-to-speech: perform it yourself, keep timing, swap voice. (@HeyGen)
- Act-Two Voices change how your recorded performance sounds to fit the character. (@runwayml)

## Voice: pace, accent, emotion tags, lip sync

*Casting and locking a voice:*

- The model casts voice from the look (age, build, clothes wear): design the look with the voice in mind. (@godswayfoundinc)
- Screen-test the voice, keep the take you like, reuse its audio in every clip; unlocked, one character drifts into several voices. (@godswayfoundinc)
- Audition voices cheaply at 480p; only the audio matters. (@godswayfoundinc)
- Voice follows the references: in Seedance keep reference images identical to keep the voice; native voices stayed consistent across a scene from fixed references. (@second_bassoon, @HashemGhaili)
- Flow: attach a fixed voice to each character ingredient. (@FlowbyGoogle)
- Test voice consistency across scenes before choosing a long-form model. (@fabianstelzer)
- Voice line: register, texture, accent mechanics (vowels vs consonants); then fixed. (@heavypulp)
- Give an LLM the sheet, ask for an ElevenLabs Voice Design prompt; add personality and habits. (@RockzAiLab)
- Remix a designed/cloned voice to change age, gender or accent. (@ElevenLabs)

*Accent:*

- Accent the model lacks? Record a consenting real speaker, 5–15 s, as voice reference. (@jaynwabueze)
- Always name the accent; left out, the model defaults to American every time. (@jaynwabueze)
- Accent word alone is not enough; reference audio does the work. (@jaynwabueze)
- Conversational read, not announcer voice. (@jaynwabueze)
- Match the reference's energy to the scene. (@jaynwabueze)
- Bracket before the line: accent, performance cue, eyeline. (@OlatundeAI)

*Delivery, pace and tags:*

- TTS prompt structure: audio profile, scene, director's notes (style, breathing, pacing, articulation, accent), sample context. (@_philschmid)
- Tags can be plain-English directions; place each exactly where the change happens, never stacked; [slow]/[fast]/[short pause]/[long pause] control timing. (@_philschmid, @GoogleAI)
- ElevenLabs v4: audio tags direct timing and mood per word. (@ElevenCreative)
- Direct breathing as part of the line. (@AdamCurleyVA)
- Pick each line's exact emotion from an emotion wheel, not 'sad'/'happy'. (@AdamCurleyVA)
- Give each line's context, or delivery misses the intent. (@AdamCurleyVA)
- Voice-director checklist: timing, scene study, character development, consistent voice across sessions. (@DamanMills)

*Voice before picture and lip sync:*

- Make or record the voice first, attach it, paste the exact script into the prompt, and tell Seedance the audio is locked so speech is not altered to fit body movement. (@ZssBecker)
- Feed a recorded dialogue track plus character image; text prompt only for direction (looks, beats). (@Uncanny_Harry)
- Lip-syncing to uploaded audio in Seedance? Also type the spoken words into the prompt. (@CuriousRefuge)
- External voice in Seedance: attach a black video carrying the dialogue audio. (@buraktuyan)
- Lip-sync at 480p in a fast model for acting, then upscale and re-render at 1080p. (@techhalla)
- Translating: condition on the original performance, not the transcript. (@ElevenLabs)

## Props: materials, wear, weight and keeping a product exact

- Do not cram every angle, label and hero shot onto one product sheet; make a separate fix sheet for the detail that breaks (e.g. label unwrapped flat). (@invideoOfficial)
- Product sheet: shape from all angles plus scale reference (hand, or person for large objects). (@invideoOfficial)
- Feed several views of a real product as ingredients. (@FlowbyGoogle)
- List product parts to keep (buttons, handle, proportions, packaging). (@Soaima_Ai)
- Pair material texture with its sound. (@Soaima_Ai)
- Labels are hardest to keep: build packaging from the flat dieline and tell the model to keep artwork exactly. (@Salmaaboukarr)
- Phone screen: record the real screen, clean it (remove the red recording dot), attach as reference. (@second_bassoon)
- Hero prop alone on green screen, locked camera, then composite. (@second_bassoon)
- State the material rule (rigid parts rotate; flexible materials bend/stretch) and forbid invented accessories. (@aimikoda)
- Character line: wear, exposed parts, how joints are built. (@aimikoda)
- Heavy objects start/stop slowly; write effort and settle. (@RobertAnim8er)
- Show weight via grip changes and mechanical play (wheels in rails). (@RobertAnim8er)
- Name which hand moves which prop, or it floats on its own. (@reidhannaford)
- Props: construction + material + story clue (how it was used). (@visignacademy)
- Show the main prop in the character's hands on the sheet. (@meAsifAi)
- Check physical tells: weightless objects, rubbery bodies, plastic-wrap sweat. (@Zyvex_0x)
- In 3D, give props their own bones in the rig. (@rewind02)
- Add secondary motion: cloth swings and settles after every stop. (@rewind02)
- Extract PBR maps from the character image to match 3D materials. (@OdinLovis)

## Anti-slop character design

- Photograph a real costume/mask as base, develop with AI. (@Kavanthekid)
- Generate from a seed with originality/authenticity rules, not by asking for 'a character'. (@aimikoda)
- Make characters deliberately less pretty. (@CharlieDFilm)
- Handheld, focus hunting, weather and atmospherics avoid the clean 'AI animation' / cheap-Pixar look. (@CharlieDFilm)
- Ban generic layouts and symmetry for its own sake in the board prompt. (@CuriousRefuge)
- Name specific skin details (pores, fine lines, under-eye texture, redness, peach fuzz), not 'realistic skin'; write imperfections with a cause (sun, age). (@frametheory058, @recap_david)
- Give each character a shape language (curves vs straight lines) and contrast characters with it; design colour by value and saturation, not only hue. (@pudding_well, @ghostmysterios)
- Fix the silhouette before details. (@rewind02)
- Test in low light; flat daylight hides waxy skin. (@sulfurscales)
- Handheld for realism; static only for establishing shots. (@second_bassoon)
- Style-tuned image model for period references; general models look generic. (@second_bassoon)
- Characters/plates in Midjourney; edit model turns them into turnarounds. (@CharlieDFilm)
- No references, default AI look; steal the grade from a real photo. (@Mho_23)
- Audiences call it fake when everyone is 25 with perfect skin, hair, teeth. (@elephant_23)

## Consistency across shots and models

- Consistency comes from a fast reference pipeline, not a perfect prompt; sometimes a staged start image beats the sheet. Plan for drift: aim 80–90%, fix the rest. (@_VVSVS)
- One clean sheet referenced in every generation. (@_VVSVS)
- Attach references in the order the prompt names them; give a 4-angle grid of the setting so the model does not guess the space. (@thefinnmckenty)
- Use a 1×4 vertical split stack, not a 3×3 grid: fewer frames keep more detail, and lost detail cannot be recovered. (@henrydaubrez, @PJaccetturo)
- Pull single frames from a grid with an extract prompt. (@techhalla)
- Replacing a character: remove the old one first, then add the new. (@henrydaubrez)
- Image model loses the style? Let the video model generate other angles; pull frames as references. (@henrydaubrez)
- Hide the face in wide shots; show it only in close-ups. (@nrqa__)
- Start frame per shot, not multi-shot. (@reidhannaford)
- One wide location plate per segment, with handoff points to other rooms. (@second_bassoon)
- For likeness from real photos she prefers Seedream. (@second_bassoon)
- Same lighting look (e.g. sodium vapour) shot to shot. (@Diesol)
- Dialogue scene: lock two over-the-shoulder start frames, reuse for every line. (@heavypulp)
- Midjourney omni-reference: lower --ow to restyle, high for fidelity. (@midjourney)
- Soul ID: 20–25 photos across angles, moods, light. (@higgsfield_ai)
- Kling Elements (also via MCP) keep identity across shots. (@Kling_ai)
- Blend captured performance with generated events via start/end frames. (@Uncanny_Harry)
- Test each model on your exact reference; face matching differs. (@YourAlphaMom)
- Short action: two clean references can be enough. (@CharaspowerAI)
- One-sheet workflows get close, not perfect. (@CuriousRefuge)
- Sceptical of one-size sheet templates; test them. (@invideoOfficial)
- Don't train a LoRA to start: test identity stability with references first; train only for a long-running character. (@MinLiBuilds)
- Open source: QwenEdit LoRA (InSubject) for consistent characters/objects from one image. (@peteromallet)
- Midjourney for concept look; another model for repeatable narrative shots. (@PJaccetturo)

## Building characters and props in code (three.js, Blender + MCP, VRM, image-to-3D)

- 3D generator makes the mesh; agent checks and fixes. (@rewind02)
- For image-to-3D, make a 4-view A-pose sheet. (@rewind02)
- Auto-rig with a VRM 1.0 humanoid preset and export GLB. (@rewind02)
- Agent audits skeleton, weights, textures, foot contact before fixing. (@rewind02)
- Send front, close-up and side views to the Blender agent. (@rewind02)
- Block out proportions before body and face. (@rewind02)
- Assign materials one by one. (@rewind02)
- Review scene with concept art pinned; agent lists problems in every clip before fixing anything. (@rewind02)
- Brief the Blender agent like a junior 3D designer. (@rewind02)
- Use a T-pose image for image-to-3D if you will auto-rig. (@DilumSanjaya)
- Expect topology cleanup after image-to-3D. (@DilumSanjaya)
- Concept art → image-to-3D → cleanup and rig → auto-animate. (@_summer_plays_)
- Mixamo libraries for standard moves; agent time only on custom motion. (@maxt3chno)
- Blender blockouts fully grey; coloured ones get copied 1:1. (@AIWarper)
- Block out scene/camera in Blender, feed with the start frame. (@reidhannaford)
- Turn reference footage into a depth map as motion reference: it removes clothes, light and room, leaving only motion. (@CuriousRefuge, @NexlowX)
- Text → video → recovered 3D motion → Mixamo rig; agent-run mocap from AI video onto a Mixamo rig gives real foot contact, no manual keyframes. (@Stefan_3D_AI, @Graalitoo)
- Colour-lock secondary assets to the character's palette. (@OdinLovis)
- Procedural three.js characters as short JSON specs. (@TimJayas)
- Scenario's open-source 3D OS: agent skills for rigging, image-to-3D, look dev. (@emmanuel_2m)

## Detail Files

Verbatim quotes, links, dates and metrics for the techniques above; open with `muse.read` for exact wording,
a prompt fragment, or to check a claim.

- `references/x-evidence-passport-sheets.md` — passport and turnaround/sheet techniques.
- `references/x-evidence-acting.md` — expressions, directing performance, model notes, performance capture.
- `references/x-evidence-voice-props.md` — voice casting, accent, delivery tags, lip sync, props/products.
- `references/x-evidence-design-consistency.md` — anti-slop design; consistency across shots and models.
- `references/x-evidence-code.md` — three.js, Blender + MCP, VRM, image-to-3D.
- `references/x-evidence-people.md` — per-person notes on the 30 named authors: finished work, evidence
  posts, red flags, follower counts at collection; open when deciding how far to trust a technique.
- `references/people.md` — fuller trust table and red-flag/exclusion list for these authors.
