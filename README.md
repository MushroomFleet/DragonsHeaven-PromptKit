# DragonsHeaven-PromptKit

A complete suite of fine-tuned, grounded prompt engineering artifacts for the **DXH (DragonsHeaven)** style — a Moebius-inspired, cel-animation aesthetic featuring organic-mechanical hybrid world-building, post-apocalyptic environments, and expressive hand-inked linework.

This PromptKit demonstrates **Pinpoint LoRA** training curation combined with **Zero Training** principles. It is designed to leverage one-shot models such as **Bytedance Seedream** and **Google Nano Banana Pro** for cloud/edge deployment, while also providing deep enhancement and augmentation routes for users of popular local models like **QWEN** and **WAN**.

Each folder contains a specialised artifact built from the trained LoRA's dataset captions. Together they provide grounded coverage across all generation tasks — text-to-image, image-to-image, image-to-video, and beyond — whether you are using the pre-trained LoRA directly or using the kit as a scaffold for prompt engineering orchestration with image references.

---

## Folder Contents

### `prompt-list/`

Contains the caption list from the trained LoRA, compiled into a **prompt list** — one prompt per line. Built for use with the **ZenkaiPrompt** custom node, which loads this file from the `/prompts/` directory, enabling batch automation that explores the trained captions when the LoRA is loaded (or during prompt engineering with LoRA stacks and image reference groups).

**Node Pack:** [DJZ-Nodes](https://github.com/MushroomFleet/DJZ-Nodes)

---

### `ENH-system-prompt/`

Derived from the prompt-list and created using the profile builder skill. Contains an **image prompt enhancement system prompt** for use with agentic LLMs (Gemini, ChatGPT, Claude, and others). When used as a system prompt sitting between the user prompt and the API/inference model, it transforms prompts toward the grounding defined in the prompt-list — the dataset captions for the LoRA we trained.

While this is just markdown and can be copy-pasted, the **DJZ-ENH** system offers a folder to easily pick these from the ENH nodes, eliminating infinite copy-paste.

**Node Pack:** [DJZ-ENH-system](https://github.com/MushroomFleet/DJZ-ENH-system)

---

### `zeroedit-profile/`

Derived from the prompt-list and created using the profile builder skill. This profile is specialised for **Edit/Instruct type prompts** — changing images directly but limited within the scope of the LoRA we are working with. Each system has a dedicated Claude skill for profile building.

**Node Pack:** [ComfyUI-ZeroEDIT-nodes](https://github.com/MushroomFleet/ComfyUI-ZeroEDIT-nodes)

---

### `zeroenh-profile/`

Derived from the prompt-list and created using the profile builder skill. Like the ENH system prompt, this will **enhance a prompt string** according to the profile template and word pools, which are limited to only trained captions used with this LoRA.

**Node Pack:** [ComfyUI-ZeroENH](https://github.com/MushroomFleet/ComfyUI-ZeroENH)

---

### `zeroprompt-profile/`

Derived from the prompt-list and created using the profile builder skill. **Billions or even Trillions of prompts in ZeroBytes** with position-as-seed. Profiles allow controls by limiting generation variation to the target subject matter. Built for fast prototyping and versatile production.

**Node Pack:** [ComfyUI-DJZ-ZeroPrompt](https://github.com/MushroomFleet/ComfyUI-DJZ-ZeroPrompt)

---

## The Zero Prompt System

| System | Purpose |
|---|---|
| **ZeroPrompt** | Make unlimited prompts |
| **ZeroENH** | Make unlimited enhancements |
| **ZeroEDIT** | Make unlimited instruction edits |

The Zero Prompt system is unique in that it is **procedurally deterministic** using the [ZeroBytes](https://github.com/MushroomFleet/Zerobytes-Skill) methodology for its internal design. The skills which accompany each node pack allow for effortless user extension of the system without author involvement.

---

## Usage

This PromptKit can be used in multiple ways:

- **With the pre-trained LoRA** — load the LoRA and use any of the included profiles/prompts for grounded generation within the DXH style.
- **Without a LoRA (Zero Training)** — use the profiles as prompt engineering scaffolds with one-shot models (Seedream, Nano Banana Pro) or image references for cloud/edge workflows.
- **With local models** — leverage the enhancement and edit profiles to steer QWEN, WAN, and other local models toward DXH-style outputs.
- **In ComfyUI pipelines** — drop the profiles into their respective node packs for fully automated batch workflows.
- **In custom pipelines** — use the artifacts directly with any system that accepts JSON profiles or markdown system prompts.

---

## 📚 Citation

### Academic Citation

If you use this codebase in your research or project, please cite:

```bibtex
@software{dragonsheaven_promptkit,
  title = {DragonsHeaven-PromptKit: Fine-Tuned Prompt Engineering Artifacts for Pinpoint LoRA Training Curation},
  author = {Drift Johnson},
  year = {2025},
  url = {https://github.com/MushroomFleet/DragonsHeaven-PromptKit},
  version = {1.0.0}
}
```

### Donate:

[![Ko-Fi](https://cdn.ko-fi.com/cdn/kofi3.png?v=3)](https://ko-fi.com/driftjohnson)
