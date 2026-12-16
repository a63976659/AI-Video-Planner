# AI Video Planner

[简体中文](./README.md) · [English](./README_EN.md)

> **Lead｜Break one long video into segments you can actually execute.**
>
> A ComfyUI plugin: AI handles planning and prompts, the official MiniMax H3 nodes handle generation, and this plugin handles splitting, continuation, joining and post-production handoff.

<img width="3830" height="1877" alt="AI视频规划师界面" src="https://github.com/user-attachments/assets/58fd4209-1137-4232-b772-d519727b6062" />

*Fig 1.1｜The AI Video Planner interface: from brief and shot list to timeline and video production.*

> **Good video = a clear goal × the right structure × executable shots × controlled rhythm.**

## Contents

> **00 / Lead｜Pick a route first, then read the details.** This guide runs in the order environment → creation → materials → reuse → saving → optimisation. On a first read, go straight through from chapter 01.

| Chapter | Topic | Read it when |
|---|---|---|
| **01** | [Install](#install) | Installing for the first time, or after a plugin update |
| **02** | [Get started](#get-started) | You want to complete one video end to end |
| **03** | [Skills creative references](#skills-creative-references) | You want to understand or extend the creative rules |
| **04** | [Materials and models](#materials-and-models) | Configuring AI services, reference images or materials |
| **05** | [Edit one segment and reuse results](#edit-one-segment-and-reuse-results) | Already generated, and you only want to change part |
| **06** | [Save and restore](#save-and-restore) | Saving, sharing or restoring a project |
| **07** | [Upscaling and acceleration](#upscaling-and-acceleration) | You want better picture or faster generation |
| **08** | [Common questions](#common-questions) | You hit a save, request or generation problem |
| **09** | [Guides and feedback](#guides-and-feedback) | Customising references or filing an issue |
| **10** | [Changelog](#changelog) | Checking what changed |
| **Appendix** | [Acknowledgments](#acknowledgments) · [Support the author](#support-the-author) | Sources, licences and how to back the project |

---

## 01Install

> **Lead｜Get the environment running before chasing length or picture quality.** This chapter covers installation, dependencies and startup only; confirm the models and nodes with a short clip first.

You need ComfyUI with its official MiniMax H3 nodes, an H3 model, a Qwen3-VL encoder, and video and audio VAEs. Start with a short clip to check your setup before increasing duration or resolution.

1. Download this repository into `ComfyUI/custom_nodes/ComfyUI-AI-Video-Planner/`, or use the commands below.
2. Install dependencies from the plugin folder using **the Python environment that runs ComfyUI**. For a portable installation, use its bundled Python.
3. Restart ComfyUI and refresh the browser. Search for **AI视频规划师** and check that the matching panel appears at the bottom of the page.

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/a63976659/ComfyUI-AI-Video-Planner
cd ComfyUI-AI-Video-Planner
python -m pip install -r requirements.txt
```

Restart ComfyUI and refresh the browser after updates too.

<details>
<summary>Optional features and dependencies</summary>

For video dependencies, uncomment the relevant entries in `requirements.txt` and install them. Each local voice model has its own `.venv-shared` while reusing the current ComfyUI Python, Torch and GPU runtime.

| Feature | What you need |
|---|---|
| Read reference videos | `imageio`, plus `imageio-ffmpeg` or `av` |
| Video editing and export | Full FFmpeg and `ffprobe`, including `libx264`, AAC, `libass` and Chinese fonts |
| Qwen3-TTS local voices | [Qwen-TTS setup](文档/技术实现/Qwen-TTS本地配音.md), with models in `ComfyUI/models/TTS/` |
| IndexTTS-2.5 local voices | [IndexTTS-2.5 setup](文档/技术实现/IndexTTS-2.5本地配音.md), with models in `ComfyUI/models/TTS/IndexTTS-2/` |
| Breeze-TTS-2 local voices | [Breeze-TTS-2 setup](文档/技术实现/Breeze-TTS-2本地配音.md), with models in `ComfyUI/models/TTS/Breeze-TTS-2/` |
| Seed TTS 3.0 cloud voices | Enter a Doubao API key in Audio Model Settings; no extra installation. See the [model, voice-library, cloning and design guide (Chinese)](文档/技术实现/Seed-TTS-3.0配音.md) |

All three local voice models use the same [installer and shared-host environment rules](文档/技术实现/本地配音便携环境.md). Each model can be installed or checked separately, and paths are updated automatically after moving the installation.

</details>

> **One-line takeaway｜Confirm the environment with a short clip, then add duration and resolution.**

---

## 02Get started

> **Lead｜Four steps to a finished video.** Load a workflow, plan the shots, generate prompts, then run and export.

![Creative loop overview](./文档/插图/创作总流程_EN.svg)

*Fig 2.1｜The minimum loop from materials and shot list to prompts and finished video.*

### 1. Load a workflow

Load the [basic workflow](./workflows/AI长视频规划师.json), select your downloaded models, and open the **AI视频规划师** panel at the bottom.

### 2. Plan your shots

Upload materials and describe your idea in **AI规划**, then click **生成规划**. Set total duration to `0` for automatic allocation. You can also skip AI planning and add segments manually.

### 3. Generate prompts

Adjust the timeline, select the segments to process, and click **AI生成提示词**. When satisfied, click **填充节点**, then check generation mode, references, and first/last frames in **提示词编辑**.

### 4. Run and export

Click ComfyUI’s **Run**. Results appear in **视频制作**, where you can trim, reorder, add voices, subtitles, and music before previewing and exporting.

> **One-line takeaway｜Load workflow → plan shots → generate prompts → run and export.**

---

## 03Skills creative references

> **Lead｜Let each piece of creative guidance do its own job.** Task skills decide how content is understood, shared capabilities provide general methods, specialty rules fix specific problems, and formula cards add structure on request.

`Skills/` is the creative-rules library shipped with the plugin. During planning the AI picks shared capabilities, specialty rules and task skills automatically from the video brief — you never choose skills by hand.

![Skills layers](./文档/插图/Skills分层_EN.svg)

*Fig 3.1｜Creative references are assembled by task and stage; the program owns requests, scheduling, checks and saving.*

### What it does well

- **Assembled on demand** — material type, target genre, rewrite mode, planning stage and trigger conditions decide what is loaded. Core text is loaded once without duplication; supporting details are read per task.
- **Layered rules** — task skills, shared capabilities, specialty rules and formula cards are maintained separately, so there are general methods and topic- or problem-specific capabilities side by side.
- **Clear boundaries** — your requirements, source-text facts, product facts, duration and the sound plan outrank formulas or style suggestions; materials, coverage, capacity and formatting are still validated by the program.
- **Defined responsibility** — Skills only provide creative method; they run no code. Model requests, task scheduling, result validation and save/restore belong to the plugin.
- **Easy to extend** — add specialty rules, references or formula cards inside the existing folders without touching other request types.

### Capabilities

- Recognises ideas, novels, scripts, explainers and product briefs, then sets the planning route and rewrite approach.
- Arranges content structure, episodes, scenes, shot order, duration, dialogue capacity and what is actually executable.
- Designs characters, locations, props, action causality, camera language and reference sheets.
- Handles character and location continuity, dialogue and sound, model fit and finished-video problem prevention.
- When a fixed narrative skeleton is needed it can supply macro structures such as the **模版公式** (template formula), without overriding your established facts or main structure.

### Coverage

- **Task skills**: idea development, novel adaptation, script fidelity, explainer, product showcase, requirement discovery.
- **Shared capabilities**: storyboard structure, general shot design, character and location continuity, duration and feasibility.
- **Specialty rules**: world rules and space, character design, content creativity, action and combat, reference-sheet rehearsal, scene-level narrative, finished-video prevention, model adaptation, object transformation, performance and sound, camera language, genre expression.
- **Formula cards**: the general video formula, with room for more cards later.

Ordinary stories and ordinary ads do not get a formula applied automatically; formula cards are used only when **模版公式** is checked or you explicitly ask for a formula, narrative skeleton or structure template.

Folder layout and customisation are covered in [Skills 目录说明](./Skills/目录说明.md) and [Skills 目录与装配说明](./文档/技术实现/Skills目录与装配说明.md) (Chinese).

> **One-line takeaway｜Skills supply the method; the program handles execution and validation.**

---

## 04Materials and models

> **Lead｜Configure models first, then prepare materials.** AI services understand and generate; the plugin sends each material to the right place.

### Configure the AI service

1. Open **ComfyUI Settings → 🎬 AI视频规划师 → API 模型配置**.
2. Choose a preset, or enter an OpenAI-compatible service URL, model name, and API key.
3. Test and save. You can assign separate models for planning, timeline rewriting, and prompt optimization.

### Configure a reference-image workflow

1. Prepare a ComfyUI workflow that outputs one image.
2. Put its JSON in [workflows/生图](./workflows/生图) and select **ComfyUI 本地工作流** under **图像模型**.
3. Enable **生成参考图** in the planning page. Saved references can be regenerated, edited, or replaced.

### Where materials go

| Location | Purpose |
|---|---|
| **AI Planning uploads** | Help AI understand the content; supports images, video, audio, and text |
| **Segment references** | Drive video generation, including first/last frames and reference materials |
| **Video Production clips** | Receive results for editing, sound, and subtitles |

Clearing planning materials also removes their draft bindings. After re-uploading files with the same names, check each segment’s references.

> **One-line takeaway｜Planning materials inform the content, segment references drive generation, production clips serve editing.**

### Data and storage paths

Runtime data is kept in three places:

| Location | Default path | Contents |
|---|---|---|
| **Config** | `%LOCALAPPDATA%/ComfyUI-AI-Video-Planner/` | `paths.json`, model settings, Skills settings, and the voice-preset index |
| **Input root** | `ComfyUI/input/ComfyUI-AI-Video-Planner/` | Media, transaction records, local references, and voice-preset assets |
| **Output root** | `ComfyUI/output/ComfyUI-AI-Video-Planner/` | Plans, projects, tasks, caches, logs, staging, diagnostics, and deliveries |

Open **ComfyUI Settings → 🎬 AI视频规划师 → Storage & Paths** to inspect usage, change the input/output roots, migrate old data, or clean runtime directories. Paths refer to the computer running ComfyUI. Changing a root does not move existing data automatically; run migration separately. Plan JSON files are stored under `plans/` in the output root.

---

## 05Edit one segment and reuse results

> **Lead｜Redo only the segment that changed.** Matching parameters, materials, models, and **重新生成编号** reuse existing results automatically.

### Rework one segment

This works best with **衔接上段** turned off:

1. Change the target segment’s prompt or references; leave the others unchanged.
2. Enable **运行** only for the target segment, disable the others, and keep **重新生成编号** unchanged.
3. Run the workflow. The target is regenerated and the others reuse matching results.

![Single-segment reuse](./文档/插图/单段结果复用_EN.svg)

*Fig 5.1｜The target segment is regenerated, other segments reuse matching results, and everything is joined into the finished video.*

**运行** allows generation but does not force a redo. With **衔接上段** enabled, neighbouring segments are generated as one chained group, so changing an earlier segment affects the rest of that group; any change inside a group forces the whole group to regenerate; toggling this option also changes result matching and requires regeneration.

> **One-line takeaway｜Change only the target segment and keep every other matching condition unchanged.**

---

## 06Save and restore

> **Lead｜Workflows keep the current project; plans keep reusable setups.**

| Method | Purpose |
|---|---|
| **Save the ComfyUI workflow** | Keep node connections, settings, and page content |
| **计划数据 → 保存 / 加载** | Save or restore segments, references, and the planning draft |
| **Settings → 数据管理** | Import, export, and manage previous plans and projects |

Share image, video, and audio files separately. Reusable prompt prefixes can be placed in `预设/`.

> **One-line takeaway｜Save both the workflow and the plan for important projects, and keep original materials separately.**

---

## Panorama framing

The standalone **全景取景** node loads an equirectangular panorama and outputs the current perspective view. Choose a file, paste an image, or connect an upstream `IMAGE`; a connected `IMAGE` takes priority when the node runs.

- Drag horizontally or vertically in the viewport. The vertical-FOV slider and the mouse wheel inside the viewport both update the same FOV parameter.
- Ratios: `1:1`, `2:3`, `3:2`, `3:4`, `4:3`, `9:16`, `16:9`, and `21:9`. The **longest edge** slider ranges from 512 to 8192 pixels in steps of 32 (default 2048); PNG downloads and IMAGE output share that size.
- **下载画面** saves the current view as PNG; the node’s `图像` output can feed the rest of the workflow.
- The selected or pasted source, yaw, pitch, FOV, ratio, and longest edge are saved with the ComfyUI workflow and restored after page switches or refreshes. Keep the original image file in its saved location.

---

## 07Upscaling and acceleration

> **Lead｜Prove a short clip first, then choose based on VRAM and quality goals.**

| Feature | Steps |
|---|---|
| **放大和重绘** | Connect the main node’s **初采产物** to **放大和重绘**, choose an upscale or redraw mode, and run |
| **SelfLift acceleration** | Connect **SelfLift配置** to the main node, use `euler`, and generate at a smaller size before finishing at full resolution |

Put H3 upscaling weights in `ComfyUI/models/latent_upscale_models/` and pixel upscalers in `ComfyUI/models/upscale_models/`.

> **One-line takeaway｜Enable acceleration and upscaling only when needed, and confirm with a short clip first.**

---

## 08Common questions

> **Lead｜Decide which step the problem belongs to first.** Saving, requests, generation and memory each have their own boundary; keeping completed results is usually faster than restarting the whole video.

**How do I keep content after a refresh?** Save the current ComfyUI workflow, and save important setups as plans too. Loading an older workflow or plan restores its older content. Keep original materials in their expected locations.

**What if generation stops?** Completed video segments remain available for reuse; unfinished segments must be generated again. AI planning can continue unfinished work when requested. Failed prompt rewriting keeps the original text and earlier completed results without automatic resending; disable segments you do not want rewritten before retrying.

**Can I switch windows during prompt generation?** The background task can continue and reconnect when you return. If you actually change the node, segments or draft, outdated results may be discarded to protect the new content.

**What does HTTP 413 mean?** The request exceeds a limit of the service or an intermediate server. Check supported material types, size limits and the upload method. Large image collections can use the supported official DeepSeek file-upload route.

**What does an incomplete response mean?** The model service or connection ended before the full response arrived. Check the service and network, then retry.

**How much memory does a long video need?** It depends on the model, duration and resolution. Joining retains the whole video’s frames in memory, so long videos may need tens of GB. Start with a lower resolution and a shorter duration.

**How do resolution and frame rate work?** Aspect ratio and the megapixel setting determine picture size; start low. H3 generates at 24 frames per second. Changing the output frame rate changes playback speed, rather than the motion designed during generation.

**Can I connect just one model input?** Yes. Connect the model needed by your current tasks; missing required models are reported clearly.

> **One-line takeaway｜Keep what is finished, locate the failing stage, then retry only that part.**

---

## 09Guides and feedback

> **Lead｜Start at the matching guide for customization or troubleshooting.**

- [Skills directory guide](./Skills/目录说明.md)
- [Prompt rewriting rules](./AI生成提示词/SKILL.md)
- [Sources and licenses](./文档/参考/Skills来源清单.json)

Report problems in [Issues](https://github.com/a63976659/ComfyUI-AI-Video-Planner/issues) with reproduction steps, the full error, ComfyUI version, GPU, and model details. Remove API keys and private content first.

> **One-line takeaway｜Reproducible steps and sanitized details make feedback more useful.**

---

## 10Changelog

> **Lead｜Read capability changes in time order.** This records what users can notice; the chapters above stay authoritative for current usage.

<details>
<summary>Show update history</summary>

See the guide above for current instructions.

**2026-12-15**: The basic workflow has been updated with a preview image. Old data is moved into Chinese-named folders automatically, with progress shown during the move and after refreshing the page. Prompt improvement now keeps the user's explicit requests to use audio and match mouth movements instead of dropping or reversing them. Personal reference recordings can be reused with more voice models, and unavailable voices are explained more clearly.

**2026-12-14**: Voice generation now includes “Compose selected recordings,” letting you set the gap, preview the result, and add it as one audio clip. SelfLift acceleration supports multiple audio files, chained generation keeps only enabled clips, and uploaded audio shows its duration.

**2026-12-13**: Replacing reference audio now updates the dialogue voice too, and clearing materials no longer removes voices by mistake. Overlapping or out-of-range dialogue is flagged early, audio previews show playback time, and editing different nodes no longer interferes with each other.

**2026-12-12**: Video Production previews now load only when you press play, reducing computer load. Timeline zoom is steadier, and shot lengths outside 0–120 seconds are flagged early.

**2026-12-11**: AI planning now handles fewer items at once by default, avoiding overload. Character, location, and prop references are designed separately to reduce mix-ups, and location images no longer include people or story actions.

**2026-12-09**: With **衔接上段** enabled, neighbouring clips are generated together for smoother transitions. Aspect-ratio text is no longer mistaken for time, too many references are fixed automatically once, changed groups are regenerated while unchanged groups are reused, the old 600-request and 120-episode limits are removed, and timeline buttons show the correct state.

**2026-12-08**: Spatial sketches are back to a simple single-scene, single-moment image. Planning reconnects after refresh or restart, storyboard regeneration cancels after a long disconnect, old auxiliary images no longer leak into results, and reminder sounds do not play repeatedly.

**2026-12-07**: The timeline shows whether each clip reused an existing result, was regenerated, or was skipped, and old statuses clear after timeline changes. Exporting to a missing folder creates it automatically.

**2026-12-06**: “Re-time by dialogue” only adjusts clips with voice audio; others stay unchanged, and durations round up to 0.5 seconds with a 0.5-second minimum. A new Video Production run clears previous settings, results from the same run can still be added, and full-segment regeneration no longer keeps old edits.

**2026-12-05**: Planning images are sent only when needed, and reference images can be queued and edited with “Edit appearance.” The basic workflow is now V4.9, step 4 can regenerate storyboards alone while keeping the originals on failure, saving long series and opening old data are more reliable, and local voice setup checks versions and keeps damaged installations instead of deleting them. Reopening Voice Timing restores audio, batch voice jobs notify on completion, lists are smoother, missing audio tracks are flagged, and the shortest waits are now 300 seconds for AI generation and 600 seconds for video generation.

**2026-12-04**: Fixed Step-5 planning false blocks, incomplete output, and empty required fields; idea and script inputs passed full testing. Step-5 output is more consistent, unnecessary lookups are reduced, repeated requests are faster and cheaper, and records of each run are kept on success, failure, timeout, or stop.

**2026-12-03**: Added Step-5 for AI planning, timeline rewriting, and prompt improvement, with automatic upgrades for older setups. Added Seed TTS 3.0 cloud voices with 69 official voices, previews, cloning, and voice design. IndexTTS checks its version on install, image generation finds local model files automatically, and all settings, materials, plans, logs, and outputs now share one storage page with tools to move old data and clean unneeded files.

**2026-12-02**: Added a voice library with filters for gender, age, language, scene, and more. You can save personal voices, clone voices, and use preview files for local cloning. Added Breeze-TTS-2 local speech with synthesis, voice design, cloning, and performance control. Audio settings now manage official, Qwen3-TTS, IndexTTS-2.5, and Breeze-TTS-2 in one place.

**2026-12-01**: Brightness, contrast, and saturation now use sliders with editable numbers. Brightness defaults to 1, so previews no longer open black. Color and canvas can be reset in one click. Volume leveling and automatic music lowering can now be heard during playback.

**2026-11-30**: Replaying a saved video now preserves edited shots, subtitles, voices, and trims. The progress bar hides when the task finishes. Added a panorama node for loading wide images, adjusting the view, and downloading the result; its settings are saved with the workflow.

**2026-11-29**: Reference-image actions now run in click order and show progress. After planning, you can switch episodes and load the selected timeline. Video Production now keeps only the final export action. Each AI prompt result refreshes its segment immediately. Failed or stopped planning can continue from saved work.

**2026-11-28**: Reference images can now be edited with a local ComfyUI workflow. Saved references can be regenerated, prompted again, or replaced individually. The prompt dialog previews the exact content being sent. Fixed a progress bar that occasionally remained visible after reference generation.

**2026-11-27**: The subtitle editor is more compact, and time fields no longer overlap. Subtitle and text times keep at most two decimal places.

**2026-11-26**: AI planning now checks whether opening cues match the opening image and repairs them once when needed. A very short line can now take just one second.

**2026-11-25**: Source-video playback now continues into the next clip. The timeline can be dragged, and long subtitles split at punctuation.

**2026-11-24**: Source-video playback now shows timed subtitles using the project’s subtitle style.

**2026-11-10**: Fixed-length videos now leave time for later scenes. You can resume with the pictures and scenes already prepared.

**2026-11-09**: Each clip can continue the previous shot or start a new one. Rewriting its description keeps the planned length.

**2026-11-07**: One prop image can show the front, side, and back, including open and closed states.

**2026-11-06**: You can generate character, location, and prop images on your computer, including characters from different angles.

**2026-11-05**: Descriptions now repeat fewer image details and focus more on movement and visual changes.

**2026-11-04**: Switching video setups now shows the content and progress of the selected setup at the bottom.

**2026-11-03**: You can make videos through an online service and disable lip-sync for individual clips.

**2026-10-31**: Very short clips can be enlarged, and all shots in a scene can be viewed together. AI prompts are generated and returned per clip, one after another by default or several at once.

**2026-10-30**: A video plan now arrives complete, lists the files it uses, and separates dialogue from background sound.

**2026-10-29**: Transitions make neighboring clips closer in brightness and color while keeping each clip’s planned length.

**2026-10-28**: Small formatting mistakes in descriptions are corrected automatically. Failures now show the specific reason.

**2026-10-26**: Added another local voice option that can add laughter, sighs, and coughs to dialogue.

**2026-10-25**: You can upload an existing recording as a voice and start previewing from any position.

**2026-10-24**: A separate voice window lets you edit lines, create recordings, or choose saved ones.

**2026-10-23**: Changing one clip’s length moves later clips and updates the total duration.

**2026-10-22**: Planning chooses guidance that fits the content and reuses previously read material when you resume.

**2026-10-21**: If planning stops with an error, finished work is kept so you can continue.

**2026-10-20**: You can voice a conversation with up to three people and adjust pauses between lines.

**2026-10-19**: When making a video from images, the opening image is selected automatically.

**2026-10-18**: You can create voices locally and save favorite voices, recordings, and avatars.

**2026-10-17**: Dialogue and narration voices can be searched and previewed before selection.

**2026-10-14**: Edit history is stored locally, with up to 20 undo steps.

**2026-10-13**: Description generation continues when you switch pages, and results are ready when you return.

**2026-10-12**: Setting a total video length now reserves time for later scenes.

**2026-10-11**: The tool reads your material, plans scenes, prepares images, and allocates time automatically.

**2026-10-10**: The editing page places preview in the middle and scrolls settings and clips independently.

**2026-10-09**: Undo and redo let you move between edits and rewritten descriptions.

**2026-10-08**: Set the total video length yourself, or enter zero to let the tool decide.

**2026-10-07**: Plans can use original images, recordings, videos, and full articles. Finished work can be recovered after an error.

**2026-10-06**: A reset button clears the current work so you can start over.

**2026-10-05**: Finished videos open in the editing page, where voices and subtitles follow trimming and reordering.

**2026-10-04**: Write your video idea in one box to see each step and generate character, location, and prop images.

**2026-10-03**: Long documents can be split into episodes, and finished videos can be viewed and saved on a separate page.

**2026-10-02**: Speaking speed and pauses can estimate clip length, and content can determine the total duration.

**2026-10-01**: Planning picks guidance to suit your idea and uses colors to show each clip’s purpose.

**2026-09-30**: Images, videos, recordings, and text can be previewed. Type @ to select a file in your request.

**2026-09-29**: The bottom panel separates requests, clips, and descriptions. Descriptions appear in batches and refresh each clip immediately. A warning appears before starting another AI request.

**2026-09-28**: A disable-subtitles switch was added to the clip list and later removed.

**2026-09-27**: Fixed a stall between steps and added an option to redraw while enlarging.

**2026-09-26**: You can create a smaller image and enlarge it to save time, and choose whether to crop images for video.

**2026-09-25**: Finished images can be enlarged or touched up and saved before continuing.

**2026-09-24**: Clips join more smoothly, and audio matches the video length.

**2026-09-23**: Each clip shows the files selected for the current run.

**2026-09-21**: The clip list supports mouse-wheel zoom, and thumbnails update when an image changes.

**2026-09-20**: The clip list can zoom up to 40 times for easier alignment.

**2026-09-19**: Changes to files or earlier clips remake affected segments, and selected segments can be retried.

**2026-09-18**: Clips stay visible with their details, and you can choose which ones receive descriptions.

**2026-09-17**: Clips can be trimmed, split, removed, or reordered, and each can receive its own description.

**2026-09-16**: Enter a topic and the tool divides the video into segments and plans each one.

**2026-09-15**: Clips are saved before joining, reducing the load of long videos and improving transitions.

**2026-09-14**: Different clip types can be mixed, and the tool chooses how to make each one.

**2026-09-13**: Image size follows your setting, with a smaller default than before.

**2026-09-12**: Fixed unreadable audio files and incorrect setup for new clips.

**Still planned**

- Keep editing a clip's description after the clip is made.

> From September 16 to 18, the tool also added ways to save and open a whole plan as a file, followed by a button to clear old results on September 19.

</details>

> **One-line takeaway｜Review changes here; for current steps, go back to the matching chapter.**

---

## Appendix AAcknowledgments

> **Lead｜This plugin stands on many open-source projects and community experience.** The lists below are grouped by host, model, voice, peer projects, references and dependencies.

<details>
<summary>Open-source projects and contributors</summary>

This plugin stands on the shoulders of many excellent open-source projects, models and tools. Listed below (by category) are the things we referenced, borrowed from or depend on, directly or indirectly. Thanks to every author and community — if anything was missed, please open an Issue.

### Host & official nodes

- **[Comfy-Org / ComfyUI](https://github.com/Comfy-Org/ComfyUI)** — the host environment. The whole "plan → split → run each segment → stitch back" is built on ComfyUI's V3 node interface, its executor and its caching machinery; the bottom panel, settings page and theme colours all reuse the ComfyUI front end.
- **ComfyUI's official MiniMax H3 nodes** — all actual video/audio generation, sampling and decoding  are done by the official nodes. This plugin deliberately never changes or forks the host; it only arranges things around them and crops/stitches their outputs.

### Generation & understanding models

- **[MiniMax H3](https://github.com/MiniMax-AI/MiniMax-H3) (MiniMax / 稀宇科技)** — the base model for multi-segment video/audio generation; the six task modes and the 24-frames-per-second time base all come from it.
- **[Qwen3-VL](https://github.com/QwenLM) (Alibaba Qwen team)** — the text encoder that lets the model understand your prompt.
- **[Kimi](https://github.com/moonshotai) (Moonshot AI) / [DeepSeek](https://github.com/deepseek-ai) and other compatible services** — provide the large-model reasoning behind "one-click planning" and per-segment prompt rewriting (over the network, zero VRAM). The preset model is Kimi-K3; custom cloud/local services ([Ollama](https://github.com/ollama/ollama), [LM Studio](https://lmstudio.ai)) are also supported.

### Local voice models

- **[Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS) (Alibaba Qwen team)** — provides preset voices, voice design and voice cloning for local speech generation.
- **[IndexTTS-2.5](https://github.com/index-tts/index-tts) (IndexTeam)** — provides reference-audio voice cloning and emotion control for local speech generation; the voice library includes reference recordings from its official demo.
- **[Breeze-TTS-2](https://github.com/breezeblue-ai/breeze-tts) (BreezeBlue)** — provides voice design, voice cloning and performance control for local speech generation.

### Peer & reference open-source projects

Much of the design drew on the open-source H3 ecosystem and similar AI-video tools (see the per-project analyses under `文档/参考/`). Special thanks to:

- **[ComfyUI-Artificial-Intelligence](https://github.com/a63976659/ComfyUI-Artificial-Intelligence)** — the knowledge-base loader, the unified list that keeps a key per model, connectivity testing and error-message extraction were referenced/ported from it.
- **[AIMixer 导演台](https://github.com/AIMixer/ComfyUI_MiniMaxH3_Director)**, **[H3-Motion-Context](https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context)**, **[H3-Multishot](https://github.com/jlucasmcrell/ComfyUI-H3-Multishot)**, **[H3-Codex-Drama](https://github.com/chiphoton/MiniMax-H3-Codex-Drama)**, **[H3-SelfLift](https://github.com/facok/comfyui-SelfLift)** — community nodes on the same MiniMax H3 pipeline; passing the internal data straight between segments, the audio continuation window, the `context_length` values, and the "check a sample segment first / don't touch the host" ideas are mutually corroborated with them.
- **[MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) (harry0703)**, **[video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) / [video-talkcraft](https://github.com/Vincentwei1021/video-talkcraft) / [anything2explainer](https://github.com/Vincentwei1021/anything2explainer) (based on [Remotion](https://github.com/remotion-dev/remotion))** — the reference frame for one-stop short-video pipelines and the "skill / recipe card / multi-layer checking" approach.
- **AIVideo_node**, **[NodeCraft AI](https://github.com/a63976659/ComfyUI-NodeCraft-AI) knowledge base** — sources of experience for large-model retry handling, settings persistence and linked UI patterns.

### Skills & knowledge-base material

- Content-planning references are stored in `Skills/`; timeline rewriting methods are stored in `AI生成提示词/`. See [the Skills directory guide](Skills/目录说明.md) for its structure and usage rules.

### Libraries & tools we depend on

- **[PyTorch](https://github.com/pytorch/pytorch) (torch)** — array maths, stitching and silence padding, i.e. all the numeric work.
- **[FFmpeg](https://ffmpeg.org) / [imageio-ffmpeg](https://github.com/imageio/imageio-ffmpeg)** — audio conversion and reading frames from reference videos.
- **[soundfile](https://github.com/bastibe/python-soundfile)** — reading audio length and samples.
- **[NumPy](https://github.com/numpy/numpy) / [Pillow](https://github.com/python-pillow/Pillow) / [aiohttp](https://github.com/aio-libs/aiohttp)** — array, image and async network capability provided by the ComfyUI main environment.
- **[PyAV](https://github.com/PyAV-Org/PyAV) (av)** — optional video-reading backend.
- **[pytest](https://github.com/pytest-dev/pytest)** — all front and back-end tests.

### Others

- The short-video storyboarding approach (hook / opening / setup / progression / conflict / climax / twist / ending / call-to-action as the jobs each segment does) draws on patterns widely circulated in the creator community.
- Thanks to every community member who filed bugs, suggestions and code changes.

</details>

---

## Appendix BSupport the author

> **Lead｜Help good tools get seen.** A star, sharing your work, or a voluntary sponsor all help the project keep going.

If this plugin helps you:

- **Star this repo**
- **Share your work** — videos made with this plugin are welcome in the Issues.
- **Sponsor**

<img width="400" height="500" alt="Donation QR code 1" src="https://github.com/user-attachments/assets/47f64c6e-cc45-4395-9b9e-29f464d12df2" />

*Fig A.1｜Donation QR code 1.*

<img width="400" height="500" alt="Donation QR code 2" src="https://github.com/user-attachments/assets/7bfb521a-6f24-4104-89c0-016dcf74834b" />

*Fig A.2｜Donation QR code 2.*

### Thanks for your support

- Thank you to **石头** (QQ: 34720803) for your suggestions, help, and red packet donation.
- Thank you to **Sorry全场** (QQ: 473148949) for your red packet donation.

> **One-line takeaway｜If the plugin helped you, a star, a shared video or feedback all count.**

---

<p align="center">
  <sub>Made with ❤️ for the ComfyUI community</sub>
</p>
