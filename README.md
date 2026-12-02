![TRUEODS — crystal double-loop identity](media/brand/trueods-v24.png)

# TRUEODS
### 360° stereo rendering for Unreal Engine.

**English** · [简体中文](README.zh-CN.md)

TrueODS renders **360° ODS and VR180 ODS** in Unreal Engine's Movie Render Queue. The **Deferred** renderer works with Lumen to preserve stereo depth and render seamless volumetrics across the panorama, with linear HDR masters available for grading. In our 8K stereo tests it averaged **1m 53s per frame in the ward** and **2m 31s in the hangar**.

**1.2.0 preview · RT Fidelity.** The upcoming update adds an optional renderer for 360° top/bottom stereo. In the hangar and ward tests, RT Fidelity kept the lighting steadier in motion than Unreal Engine Path Tracing at 128 samples and took about a third of the render time. On one RTX 5090, the hangar averaged 14m 06s per stereo frame with RT Fidelity and 42m 10s with 128-sample Path Tracing.

Supported volume types include **height fog and volumetric fog, mesh-based volume materials, Local Fog Volumes, Volumetric Clouds, and VDB / Heterogeneous Volumes**. Niagara sprites and ribbons render seamlessly with default settings, using either CPU or GPU simulation. No additional configuration is needed. Particle cards for steam, rain, airborne dust and smoke, as well as custom fog effects, are also supported.

<sub>These 1.2.0 test sequences are 8192 × 4096 per eye. Each average uses the elapsed time for the complete job divided by 28 rendered stereo frames.</sub>

[Explore TRUEODS](https://github.com/trueodsofficial/trueods) · [Sample downloads](https://github.com/trueodsofficial/trueods#sample-downloads) · [Quick start](https://github.com/trueodsofficial/trueods/blob/main/docs/QUICKSTART.md) · [Get support](https://github.com/trueodsofficial/trueods/blob/main/docs/SUPPORT.md)

## From one workstation to a production team

| TrueODS (base edition) | TrueODS Distributed |
| :--- | :--- |
| A complete stereoscopic panorama workflow for independent creators and single-workstation projects. | Everything in the base edition, plus **Engine-Level Temporal Lock** and **Multi-Machine Rendering** for team production. |

**TrueODS Distributed keeps scene timing consistent across separately rendered segments.** Multi-Machine Rendering automates configuration checks, frame-range allocation, and output completeness checks; you deploy the project and start or resume rendering on each machine yourself. Unbaked simulations, random or externally driven effects, and lighting or effects that need several frames to settle may still require caching, warm-up and checks at segment boundaries.

[Compare the editions →](https://github.com/trueodsofficial/trueods/blob/main/docs/EDITIONS.md)

[TrueODS base edition rendering tutorial (English)](https://youtu.be/SjReJf0U9AI) · [Multi-machine rendering tutorial (English)](https://youtu.be/oX5Qz-8jCqE)

## Correct stereo parallax in every direction

![Interior — alternating left and right eye](media/showcase/interior-stereo.webp)

[JPG · 26.5 MB](https://github.com/trueodsofficial/trueods/releases/download/samples-20260928/coffee01_00108409.jpg) · [PNG original · 295.8 MB](https://github.com/trueodsofficial/trueods/releases/download/samples-20260928/coffee01_00108409.png)

<sub>Ghosting at the top and bottom poles comes from Pole Mono Merge, not a rendering artifact.</sub>

A left/right-eye preview of a stereo panorama. [See more renders and output details →](https://github.com/trueodsofficial/trueods#see-the-result)

<sub>Environment: [Coffee Shop Environment](https://www.fab.com/listings/a0c7819e-a61d-4a19-8d3b-f0f5e584e6e0) by **Leartes Studios**.</sub>

## Stay in touch

- **Documentation:** [TRUEODS product guide](https://github.com/trueodsofficial/trueods)
- **Before buying:** [Pre-sales questions and demos (Telegram)](https://t.me/+jWlt-pgGHtRlOGUx) · [WhatsApp](https://chat.whatsapp.com/KEIad2ctdbb1oQp1wuYheH?mode=gi_t)
- **Email:** [trueodssupport@gmail.com](mailto:trueodssupport@gmail.com)
- **Support group:** [Request to join the Telegram support group](https://github.com/trueodsofficial/trueods/blob/main/docs/COMMUNITY.md) — email proof of purchase to receive an invitation link.
- **Available on Fab:** [TrueODS (base edition)](https://www.fab.com/listings/ad60562e-7897-46f6-995b-6e75639972fb) — **Personal: US$399.99** · [TrueODS Distributed](https://www.fab.com/listings/c6178ce6-987a-4b29-9f55-033ed30df4bf) — **Personal: US$1,499.99**.
