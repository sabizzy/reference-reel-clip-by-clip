# Reference Reel Clip-by-Clip

## Rule
Never render one long Reel in one pass. Build standalone clips max 10s, approve each, then stitch.

## Reference-image gate
1. Extract reference frames at 0, 0.5, 1, 2, 3, 5, 7, 9s and transcribe word timings.
2. Create style target stills for each beat before animation.
3. Judge pass/fail: black void, grayscale diorama, one accent, scene scale, camera angle, caption size/position, counting-number placement, asset detail, lighting, reflections, no blur/upscale.
4. Regenerate/rebuild stills until pass. Only then animate matching the approved still.
5. QA contact sheet at 2fps + full-res crops; fix minor clipping, sliding, pop-ins, text overlap, audio distortion.

## Clip 1 grammar learned
Bird's-eye garage -> camera dives/moves into garage -> old epoxy peeling close-up -> numbers count on spoken money -> calendar/time prop -> homeowner/installer consequence. Every sentence changes scale/environment; camera lands on spoken noun. Captions small top-centre, keyword in blue selection box. Count starts before/with spoken number and settles on it.

## Quality gates
Native 720x1280 minimum matching reference container, 30fps unique frames, no upscale/duplication, PNG/high-quality JPEG intermediates, CRF 16-17, stereo 48kHz, -14 LUFS approx, true peak below -1dBTP, no saturation/clipping. New assets only; never reuse rejected the example/v2/v3 assets. Voice pace 188-196wpm target; captions word/phrase synced from measured boundaries.

## Fail signs
One static set, toy car/worker, metal-fin peel, huge labels, bright speckle floor, invisible layers, long freeze, generic TTS rush, mono/distorted audio, container metadata hiding low-res render.

## Automatic QA gate before delivery (mandatory)
Do not deliver on render completion. Loop: stills at 0,1,2,3,4.5,6,7.5,9s -> contact sheet 2fps -> compare reference first 10s -> list failures with timestamps -> fix -> re-render stills -> only full render when stills pass -> final contact sheet + ffprobe + volumedetect/loudnorm. Fail automatically for: black-box roof, gravel/checker floor, metal-fin peel, clipped van/person, mannequin hero, unreadable captions, count not settling on spoken number, static camera, pop-in props, mono/clipping/distortion, upscale/duplicated frames. If any fail remains, keep looping; never return known-bad clip as fixed.

## Clip01 v2/v3 lessons (2026-12-23)
V2 FAIL: wire cage, gravel floor, metal-fin peel, floating calendar, mannequin, clipped van, tiny captions, small count, static ending, -15.5 LUFS.
V3 improved (huge count settling ~2.5s, -14.01 LUFS TP-2.53, 300 unique frames, continuous camera, readable captions/phone, van in frame) but still NOT reference pass: diorama too small, bottom half empty black, peel reads as pale patch not hero curl, toy van/person, blank face, TTS voice. Next loop must fill frame like reference final beats, hero peel close-up scale change, larger detailed assets. Never label improved as pass.

## Clip01 v4/v5 lessons (2026-12-23)
Fill frame: tighten camera keys ~25% vs v3, hero peel close-up scale change at peeling beat (dive/orbit/push synced to speech AND action: count settles on money, push lands on peeling, pull-back on consequence, roll during dive/orbit, level on CTA). Larger detailed person (face/logo) and van (grille/logo/handles); phone overlay centre, never occluding van/person. Flake texture: irregular polygonal chips, dark base, muted tones — bright/large chips read as gravel, iterate stills. Render sequential 40-frame chunks; parallel chunks time out/contend. Honest gate: TTS voice + low-poly assets are NOT 100% reference parity; never claim pass on those terms.

## Clip01 v6 tools (2026-12-23)
Voice: Kokoro-82M via kokoro-onnx (Apache-2.0 weights/code), local CPU, voice am_michael speed 1.05; clearly more human than Piper, still TTS not a human narrator. Model/voices in the local project files Chatterbox (MIT) is expressive/cloning tier but GPU-leaning + watermark; not used.
Assets: Poly Haven/Kenney/KayKit CC0, Quaternius commercial (check per-pack licence, save copy). No sign-in assets used in v6; detailed procedural person (beard/jacket/logo/phone), van (grille/mirrors/handles/wheels), wireframe garage outline fading to solid = reference black-void grammar. Grayscale palette, azure only accent, warm window muted.
Stills QA rounds: peel curl too high = black sail (fail), too low = flat patch; person scale/position must avoid clipping at mid camera keys; roof ghost opacity .38 fade by ~1s.

## Clip01 v7 lessons (2026-12-23)
Exact CC0 Kenney van/worker downloaded+logged+GLTF-integrated but style-FAIL (toy mini character, green toy van) vs reference modelled grayscale assets — licence-exact does not equal style parity; stills-test downloaded assets, hide/reject if toy. Mac Blender hero assets remain parity route. Grayscale grade saturate~.38, captions ~30px, count ~68px match reference hierarchy better. Peel hero: larger sheet + bright underside + closer camera; curl >~1.5 = black sail fail.
Voice v7: Chatterbox Turbo (MIT, local CPU, default voice no cloning, PerTh watermark) > Kokoro prosody (LRA 4.3 vs 3.4); Kokoro cleaner fallback. Neither = human/Government Officer. Gotchas NO_PROXY=localhost,127.0.0.1, HF_HUB_DISABLE_XET=1.

## Clip01 v8 parity route (2026-12-23, Mac-blocked)
Mac offline (last seen 2026-12-22, node_offline, no wake path) blocks Blender hero render + CapCut Government Officer. Package prepared at the local project files Blender build script (modelled van/person/peel/garage, grayscale+azure, Cycles, camera dive+roll/push-on-peeling/orbit/pull-back synced speech+action, count settles f75), timeline sync doc, Government Officer/human narrator route, assemble.sh, every-term QA checklist. Run stills->QA loop->render only when Mac back. No pass claimed; TTS/low-poly never parity.
