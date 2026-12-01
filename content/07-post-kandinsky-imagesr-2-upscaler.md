# Kandinsky ImageSR 2.0: an MIT-licensed image upscaler on Hugging Face

- **Author:** Victor M ([@victormustar](https://x.com/victormustar)), Head of Product at Hugging Face
- **Posted:** Sat 28 Nov 2026, 20:01 UTC
- **Source:** https://x.com/victormustar/status/2126768426118992266
- **Stats at capture (1 Dec 2026):** 120,698 views · 1,953 likes · 126 reposts · 24 quotes · 47 replies · 2,287 bookmarks
- **Captured via:** Apify (`xquik/x-tweet-scraper` for the post, `apidojo/tweet-scraper` for replies). Model card and demo files read from the Hugging Face API. All t.co links expanded.

## Attached video

<p align="center"><a href="https://raw.githack.com/HossamSalemOnline/fable-5.2-motion-design/main/docs/media/e07-ksr-demo.mp4"><img src="../docs/media/e07-ksr-demo-poster.jpg" width="520" alt="Video, 40 s, 1080x1080"></a><br>
<sub>▶ Video, 40 s, 1080×1080 (1:1), full resolution so the upscaling detail is visible · <a href="https://raw.githack.com/HossamSalemOnline/fable-5.2-motion-design/main/docs/media/e07-ksr-demo.mp4">MP4</a></sub></p>

## Full post text (verbatim, links expanded)

One of the best image upscaler I've tried (generated pixels fit the originals so well) but this time it's MIT licensed and available on Hugging Face 🤯

## Victor's follow-ups

> **[Reply](https://x.com/victormustar/status/2126768559124877477):** try it here (or ask your agent to by passing the URL) https://huggingface.co/spaces/kandinskylab/Kandinsky-ImageSR-2.0-Demo

> **[To Louis Maddox](https://x.com/victormustar/status/2126777133615718529)**, who asked "Ooh how's it on text...": it's good 👌

## Other replies

| Who | Reply |
|---|---|
| [Negative Disorder](https://x.com/sin_management/status/2126835656383152541) | Damn !! ..so good ! Usually the problem with upscalers is that they fabricate shit too much , and change the original. This is so damn good. |
| [Behnam](https://x.com/OrganicGPT/status/2126786638374383697) | Anything like this for video? *(Yes: see Kandinsky 6.0 Video Super-Resolution below.)* |
| [Jason Kneen](https://x.com/jasonkneen/status/2126818055246217658) | Holy crap! amazing |
| [Ivail](https://x.com/Ivaiill/status/2126810431377310163) | I have it, and it is good one |
| [Turbo Monkey](https://x.com/graycode007/status/2127031151042977950) | you can do all this on replicate. its cheap too |
| [Yote](https://x.com/Pneumatic_Yote/status/2126810609387995302) | Somehow, Kandinsky returned. I remember when it was RuDall-E. |
| [Joshua Wilson](https://x.com/JoshuaPWilson/status/2127192183363211285) | Photo of the Drawing Room at my house just outside of Clonmel, Ireland from the 1800s. Before and after. Cleaned up just a little bit. Marlfield House was burned during the troubles of the 1920s, restored, but not to the quality when it was originally built in 1785. I tried two *(7 images below)* |

<details><summary>Joshua Wilson's before/after images (7)</summary>

<p>
<img src="../docs/media/e07-reply-jw-1.jpg" width="240"> <img src="../docs/media/e07-reply-jw-2.jpg" width="240"> <img src="../docs/media/e07-reply-jw-3.jpg" width="240"> <img src="../docs/media/e07-reply-jw-4.jpg" width="240"> <img src="../docs/media/e07-reply-jw-5.jpg" width="240"> <img src="../docs/media/e07-reply-jw-6.jpg" width="240"> <img src="../docs/media/e07-reply-jw-7.jpg" width="240">
</p>
</details>

---

## The model: Kandinsky ImageSR 2.0

| | |
|---|---|
| **Made by** | [Kandinsky Lab](https://kandinskylab.ai/) |
| **What it does** | One-step image enhancement at native resolution (**×1**) and super-resolution at **×2** and **×4** |
| **Licence** | **MIT** for the transformer and pipeline. The bundled VAE comes from FLUX.1-schnell (Apache-2.0). Commercial use is allowed. |
| **Released** | 24 Nov 2026 on Hugging Face (564 likes at capture) |
| **Size** | BF16 transformer, 7.39 GiB on disk |
| **Links** | [Model](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0) · [Demo Space](https://huggingface.co/spaces/kandinskylab/Kandinsky-ImageSR-2.0-Demo) · [GitHub](https://github.com/kandinskylab/kandinsky-image-sr) |

### Demo examples (from the official Space)

| Input (bicubic upscale) | Kandinsky ImageSR 2.0 |
|:---:|:---:|
| <img src="../docs/media/e07-ksr-manhattan-bicubic.png" width="320"> | <img src="../docs/media/e07-ksr-manhattan-result.png" width="320"> |
| <img src="../docs/media/e07-ksr-apple-bicubic.png" width="320"> | <img src="../docs/media/e07-ksr-apple-result.png" width="320"> |

<sub>Manhattan, 1932 and apple blossoms. Credits are in the Space's [credits file](https://huggingface.co/spaces/kandinskylab/Kandinsky-ImageSR-2.0-Demo/blob/main/assets/examples/credits.md).</sub>

### Four ways to run it

| Route | Best for | How |
|---|---|---|
| **Browser demo** | Trying it now, no setup | [Open the Space](https://huggingface.co/spaces/kandinskylab/Kandinsky-ImageSR-2.0-Demo), or give the URL to your agent, as Victor suggests |
| **ComfyUI** | Node workflows | Search **Kandinsky ImageSR 2.0** in ComfyUI Manager, or run `comfy node registry-install kandinsky-imagesr`, then load the example workflow from the [ComfyUI guide](https://github.com/kandinskylab/kandinsky-image-sr/tree/main/comfyui) |
| **Python (diffusers)** | Scripts and agent pipelines | Code below |
| **Smaller GPUs** | Less VRAM | [GGUF Q8_0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0-GGUF) (14,098 downloads) or [INT8 ConvRot](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0-INT8-ConvRot) for ComfyUI |

### Python inference (verbatim from the model card)

Install PyTorch for your CUDA version, then:

```bash
pip install "kandinsky-image-sr @ https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0-GGUF/resolve/main/python/kandinsky_image_sr-1.1.1-py3-none-any.whl"
```

```python
import torch
from kandinsky_image_sr import KandinskyImageSRPipeline

pipe = KandinskyImageSRPipeline.from_pretrained(
    "kandinskylab/Kandinsky-ImageSR-2.0",
    dtype=torch.bfloat16,
).to("cuda")
image = pipe("input.png", upscale_factor=1, creativity=4).images[0]
image.save("output.png")
```

**Creativity** runs from 0 to 8 at each scale; 4 is the default. Lower stays closer to the original, higher invents more detail.

| Scale | Default `t` | Range |
|---:|---:|---:|
| ×1 | 0.05 | 0.005–0.118 |
| ×2 | 0.15 | 0.07–0.30 |
| ×4 | 0.244 | 0.17–0.38 |

### Speed on an H100 (1024×1024 input)

| Scale | Eager | Compiled |
|---:|---:|---:|
| ×1 | 0.327 s | 0.172 s |
| ×2 | 2.86 s | 1.46 s |
| ×4 | 7.96 s | 4.04 s |

Compiled ×4 peaked at 9.35 GiB VRAM. 2048² → 8192² (×4) took 19.56 s on one H100 and 11.88 s on two.

### For video: Kandinsky 6.0 Video Super-Resolution

Same lab, for upscaling video: [Demo](https://huggingface.co/spaces/kandinskylab/Kandinsky-6.0-VSR-Demo) · [Model](https://huggingface.co/kandinskylab/Kandinsky-6.0-VSR-2.0-distilled2steps-Diffusers) · [GitHub](https://github.com/kandinskylab/kandinsky-video-sr)

## Where it fits in this hub

Use it as the **finishing pass** on stills before they go into a motion pipeline: upscale AI-generated frames, logos or reference images to ×2 or ×4 before animating, or clean up old photos at ×1. Because it's MIT-licensed, the output is safe for client work. For whole clips, use the video model above.
