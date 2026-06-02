# ComfyUI-Bernini

Backport of [ComfyUI PR #14216](https://github.com/Comfy-Org/ComfyUI/pull/14216) (Bernini in-context conditioning for Wan 2.2 video) as a standalone custom node pack.

Use this to try Bernini **without** switching your whole ComfyUI install to kijai's `bernini` branch. When the PR merges into official ComfyUI, you can remove this pack; the plugin detects built-in support and skips patching.

## What it does

- **`BerniniConditioning`** — encodes source video / reference video / reference images into `context_latents` on positive & negative conditioning (same node as upstream `comfy_extras/nodes_bernini.py`).
- **`BerniniPromptEnhancer`** — task-aware prompt-enhancement request builder adapted from the official ByteDance Bernini repository. It emits separate `system_prompt` / `user_prompt` outputs for external LLM nodes, plus a combined `llm_prompt` fallback.
- **`BerniniPromptResultParser`** — parses an external API node response into the final enhanced Bernini prompt.
- **Runtime patches** — applies the PR changes to `WanModel` (`comfy/ldm/wan/model.py`) and `WAN21` (`comfy/model_base.py`) at import time.

## Requirements

- Recent **ComfyUI** with V3 nodes (`comfy_api.latest`, `ComfyExtension`).
- **Wan 2.2** workflow stack (e.g. standard Wan video loaders / samplers).
- **Bernini weights** (same structure as Wan 2.2), e.g. [Kijai/WanVideo_comfy_fp8_scaled/Bernini](https://huggingface.co/Kijai/WanVideo_comfy_fp8_scaled/tree/main/Bernini).

## Install

```bash
cd /path/to/ComfyUI/custom_nodes
git clone <this-repo> ComfyUI-Bernini
# restart ComfyUI
```

Or copy the `ComfyUI-Bernini` folder into `custom_nodes/`.

## Usage

1. Build a Wan 2.2 video workflow (load Bernini checkpoint + VAE + text encoder as in upstream examples).
2. Add **Bernini Conditioning** under `conditioning/video_models`.
3. Wire `positive` / `negative` / `vae`, set `width` / `height` / `length`, then connect optional inputs:

| Inputs connected | Task |
|------------------|------|
| none | t2v |
| `source_video` | v2v |
| `source_video` + `reference_images` | rv2v |
| `reference_images` only | r2v |
| `source_video` + `reference_video` | video insertion (ads2v) |

4. Use the node's `latent` output as the empty latent for sampling.

### Prompt enhancer

The official Bernini inference scripts recommend `--use_pe` for prompt enhancement. In this plugin the prompt enhancer does not call any API internally. It builds the official task-aware request so you can use any OpenAI-compatible, Gemini, Claude, or custom API node.

Recommended graph:

1. Add **Bernini Prompt Enhancer**.
2. Connect `system_prompt` to your LLM node's system input and `user_prompt` to its user/message input.
3. For vision tasks, also connect the same `source_video` / `source_image` / `reference_images` to that API node.
4. Connect the API node's text output to **Bernini Prompt Result Parser**.
5. Use the parser's `enhanced_prompt` output as the prompt for text encoding.

If your API node only supports one prompt input, use the combined `llm_prompt` output instead. `api_prompt` is kept as the raw official user prompt for compatibility.

For `r2v`, `r2i`, `rv2v`, and `vrc2v`, connect the enhancer's `json_mode` output to the parser's `json_mode` input. If your API node supports JSON response mode, enable it for those tasks.

Connect optional media inputs to match the official task routing:

| Task type | Media inputs |
|-----------|--------------|
| `t2v`, `t2i` | none |
| `v2v`, `mv2v`, `ads2v` | `source_video` |
| `i2i`, `i2v` | `source_image` |
| `r2v`, `r2i` | `reference_images` |
| `rv2v`, `vrc2v`, `vi2v` | `source_video` + `reference_images` |

See the PR description and kijai's test workflow when published.

## Notes

- Patches only affect **`WanModel`** / **`WAN21`** (Bernini targets Wan 2.2-A14B). Other models are unchanged.
- If your ComfyUI already includes PR #14216, patches are skipped automatically.
- This is a **preview** of upstream code; prefer official ComfyUI once merged.

## License

Derived from ComfyUI (GPL-3.0). See upstream ComfyUI license.
