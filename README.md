# Assessment 1 – Output 2: Add an Object & Remove an Object

## Project Overview

This project performs two separate object-level edits on a photograph using **ComfyUI** and an **SDXL inpainting** workflow:

1. **Remove an object** — a chair (with a piece of cloth/jacket draped on it) present in the original photo is removed, and the space is filled in with a natural continuation of the wooden deck flooring.
2. **Add an object** — a new object (a brown laptop bag) is added onto the café table in the photo, blended in with matching lighting, perspective, and shadow.

Both edits use the same core technique — **masked inpainting** — where only a manually selected region of the image is regenerated, while the rest of the image is left untouched.

---

## Input

- **Source image:** `pexels-deepak-tare-979654-14967416.jpg`
- **Scene:** A person seated at a wicker table in an outdoor garden café, with additional chairs and a cloth item in the background.

---

## Model Used

- **Checkpoint:** `sd_xl_base_1.0.safetensors` (Stable Diffusion XL Base 1.0)
- **Sampler:** `dpmpp_2m`
- **Scheduler:** `karras`

---

## Workflow (ComfyUI)

Both tasks use the same node structure and are provided as two separate workflow files:

- `Assessment_1_Output_Remove_an_object.json`
- `Assessment_1_Output_Add_an_object.json`

**Pipeline:**

```
Load Image (with a manually painted mask via the built-in Mask Editor)
   → VAE Encode (for Inpainting)   (encodes image + mask into latent space)
   → KSampler                      (regenerates content only inside the masked region)
   → VAE Decode
   → Save Image
```

The mask for each task was created manually in ComfyUI's **Mask Editor** (right-click the Load Image node → *Open in Mask Editor*) by brushing over:
- The chair + draped cloth (for the **removal** task), or
- An empty area of the table (for the **addition** task).

---

## Task 1: Remove an Object (Chair)

### Settings

| Node | Setting | Value |
|---|---|---|
| VAE Encode (for Inpainting) | grow_mask_by | 20 |
| KSampler | steps | 30 |
| KSampler | cfg | 7.0 |
| KSampler | denoise | 0.95 |

### Prompts

**Positive:**
> empty outdoor garden cafe floor, wooden deck flooring continuing naturally, clean empty space, matching lighting and shadows, photorealistic, seamless, no chair, no furniture

**Negative:**
> chair, wicker chair, furniture, blurry, distorted, artifacts, watermark, low quality, mismatched lighting, visible seam

### Result
`ComfyUI_00030_.png` — the chair and cloth item are fully removed and replaced with a seamless continuation of the wooden deck floor. No visible patch, smudge, or seam at normal viewing scale.

**Note:** An earlier attempt at `denoise = 0.80` produced a weak, incomplete generation (a soft, undefined smudge instead of clean flooring). Raising `denoise` to `0.95` produced a clean, fully generated result — the higher value was needed for the model to fully regenerate the masked region rather than only partially blend it.

---

## Task 2: Add an Object (Laptop Bag)

### Settings

| Node | Setting | Value |
|---|---|---|
| VAE Encode (for Inpainting) | grow_mask_by | 20 |
| KSampler | steps | 30 |
| KSampler | cfg | 7.0 |
| KSampler | denoise | 0.95 |

### Prompts

**Positive:**
> A clear Brown laptop bag on the table, realistic, well defined shape, photorealistic, natural shadow, detailed

**Negative:**
> blurry, distorted, deformed, artifacts, watermark, low quality, transparent, unclear shape, floating object

### Result
`ComfyUI_00039_.png` — a brown laptop bag is added onto the glass table, with a consistent shadow and lighting that matches the rest of the scene.

**Notes on iteration:** Two earlier attempts were made before this result:
1. A first attempt (targeting a coffee cup) at low mask size produced only a faint, transparent blur instead of a defined object — the mask region was too small and the prompt referenced "glass table reflections," which caused the object itself to render as translucent.
2. A second attempt reused a workflow whose **negative prompt still contained leftover terms from the removal task** (e.g. "chair", "furniture"), which conflicted with the new positive prompt and produced an undefined gray blob.

Building a **fresh workflow** with a clean, task-specific negative prompt (and a properly sized mask) resolved both issues and produced a well-defined, realistic object.

---

## Installation / Setup Steps

1. Install [ComfyUI](https://github.com/comfyanonymous/ComfyUI).
2. Download `sd_xl_base_1.0.safetensors` and place it in:
   ```
   ComfyUI/models/checkpoints/
   ```
3. Launch ComfyUI and open `http://127.0.0.1:8188` in your browser.
4. Load the desired workflow JSON (drag-and-drop onto the canvas, or *Workflow → Open*).
5. In the **Load Image** node, upload the source image.
6. Right-click the **Load Image** node → **Open in Mask Editor** → paint over the region to remove/add content in, then save.
7. Click **Run** and wait for the queue to reach 0 active / 100% complete.
8. The result is saved via the **Save Image** node and also written to `ComfyUI/output/`.

---

## Output Files

| File | Description | Resolution | Format |
|---|---|---|---|
| `ComfyUI_00030_.png` | Object removed (chair + cloth) | Landscape, > 720px | PNG |
| `ComfyUI_00039_.png` | Object added (laptop bag) | Landscape, > 720px | PNG |

Both outputs meet the assignment's minimum resolution (720px) and landscape orientation requirements.

---

## Known Limitations

- Because masking was done manually via the Mask Editor's brush tool, mask precision depends on how carefully the region was painted — a tighter, more accurate mask around the target object generally gives cleaner results.
- High denoise values (0.90–0.95) were needed for both convincing removal and convincing addition; lower values (e.g. 0.65–0.80) tended to under-generate, leaving faint traces or undefined blurs instead of fully replacing/adding content.
- Reusing a workflow across different tasks without updating the negative prompt caused a conflicting/undefined result — each task's workflow should be treated independently, with prompts specific to that task.
- Results can vary between runs due to the randomized seed in the KSampler node.

---

## Repo Contents

```
├── README.md
├── pexels-deepak-tare-979654-14967416.jpg           # source image
├── Assessment_1_Output_Remove_an_object.json         # ComfyUI workflow (remove chair)
├── ComfyUI_00030_.png                                # output: chair removed
├── Assessment_1_Output_Add_an_object.json             # ComfyUI workflow (add laptop bag)
└── ComfyUI_00039_.png                                # output: laptop bag added
```
