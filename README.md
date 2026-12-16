# Hi, I'm Shitij Halder 👋

![Profile Views](https://komarev.com/ghpvc/?username=ShitijHalder&color=green)

## About Me

BCA student at DIT University, Dehradun. Developer, researcher, photographer.
My work sits at the intersection of computer vision, systems programming, and web development.
I build things that have to actually work in production, not just on paper.

I come from an Android custom ROM maintenance background, which turns out to be a solid
foundation for low-level systems thinking. I'm also a space enthusiast, and I care more
about what I ship than what's printed on a transcript.

- 🔭 Currently working on: **GlyphMotion** (4K multi-object tracking) and **Android custom ROM maintenance for the Nothing Phone 3a**
- 🌱 Currently exploring: **Python (ML/CV stack), C, CUDA optimisation, Tailwind CSS**
- 💬 Ask me about: **Computer vision, video pipelines, Android internals, privacy, IoT, network fundamentals**
- 📫 Reach me: [shitijhalder4@gmail.com](mailto:shitijhalder4@gmail.com) · Telegram [@shitijnotop](https://t.me/shitijnotop)

---

## Projects

### [Project GlyphMotion](https://projectglyphmotion.studio/) · [GitHub](https://github.com/ProjectGlyphMotion)

A 4K multi-object tracking pipeline built from scratch, now at **v5.0**.

**What it does:** you give it a video. It finds every person or object in every frame, gives
each one an ID that stays the same through the whole clip (even when they cross paths, get
blocked by someone else, or the camera cuts to another shot), and writes out a 4K video with
the boxes and IDs drawn on top, audio included.

**How it's built**

- **3-thread async architecture:** one thread reads and decodes frames, one runs the detector
  and tracker, one encodes the output. They hand frames to each other through bounded queues
  (30 frames), so the GPU never sits waiting on disk or the encoder, and memory stays flat
  instead of growing with video length.
- **YOLOv8m on CUDA:** detection runs at 1920 px for speed. The boxes are then drawn onto the
  original-resolution frames, so the output is still full 4K.
- **NVENC HEVC output:** encoding happens on the GPU's hardware encoder, which keeps the CPU
  free and the files small.
- **Relational tracking with no extra ReID network:** the usual way to keep IDs correct after
  an occlusion is to run a *second* neural network (e.g. OSNet) that gives each person an
  appearance "fingerprint". GlyphMotion skips that. It reuses features the detector has
  already computed, adds a small colour histogram, and then uses *relationships* between
  people (who was next to whom, who was seen together) to decide which ID belongs where.
  That cuts VRAM use (about 140 MB vs 170 MB at batch 1) and keeps the pipeline simple to run
  on a 6 GB laptop GPU.

**The honest trade-off:** a dedicated external ReID network is still more accurate on
DanceTrack (see the results below). GlyphMotion's pitch is close accuracy without the second
network, plus better handling of hard camera cuts.

<details>
<summary><b>🔧 End-to-end pipeline diagram</b></summary>

<br>

```mermaid
flowchart TB
    IN["Input video<br/>any phone / camera footage"]

    subgraph PRE["Pre-flight: recon.py (private)"]
        direction TB
        R1["FFprobe codec analysis<br/>VFR, yuvj420p, BT.601 / smpte170m,<br/>HDR, interlacing"]
        R2{"Problems<br/>found?"}
        R3["FFmpeg normalise to<br/>CFR, yuv420p, BT.709<br/>temp file in /tmp, cleaned up in finally"]
        R1 --> R2
        R2 -->|yes| R3
    end

    subgraph PASS1["Pass 1: async tracking pipeline"]
        direction TB
        T1["Reader thread<br/>decode frames"]
        Q1[["Bounded FIFO<br/>30 frames"]]
        T2["Inference thread<br/>YOLOv8m, CUDA, FP16<br/>processed at 1920 px"]
        TRK["Tracking core<br/>see diagram below"]
        T1 --> Q1 --> T2 --> TRK
    end

    ST["TrackletGraphStitcher<br/>merges fragmented tracklets<br/>max gap 60 frames"]

    subgraph PASS2["Pass 2: render and encode"]
        direction TB
        W1["Native-res overlay rendering<br/>boxes and IDs drawn at 4K"]
        Q2[["Bounded FIFO"]]
        W2["Writer thread<br/>FFmpeg stdin pipe"]
        ENC["hevc_nvenc<br/>p4, VBR, CQ 24"]
        W1 --> Q2 --> W2 --> ENC
    end

    OUT["Output: 4K HEVC video<br/>audio multiplexed"]

    IN --> PRE
    R2 -->|no| T1
    R3 --> T1
    TRK --> ST --> W1
    ENC --> OUT
```

</details>

<details>
<summary><b>🎯 Tracking core diagram (per frame)</b></summary>

<br>

```mermaid
flowchart LR
    D["YOLOv8m detections"] --> F["Appearance features<br/>P3 stride-8 via roi_align, 768-dim<br/>+ 16-bin HSV = 784-dim"]
    F --> A["Association<br/>BoT-SORT + shared GMC"]
    A --> B["5-slot occlusion-frozen<br/>prototype bank"]
    B --> TAI["TAI duplicate-spawn<br/>suppression"]
    TAI --> ISL{"Archipelago:<br/>spatial islands"}
    ISL -->|"trivial: 1 track, 1 detection"| OK["Keep tracker assignment"]
    ISL -->|"collision: tracks converge"| Q["Exact QUBO solve<br/>with Lowe margin gate"]
    OK --> WG["Witness Gossip Graph<br/>co-observation consensus"]
    Q --> WG
    WG --> CUT{"Hard cut<br/>detected?"}
    CUT -->|no| ID["Stable track IDs"]
    CUT -->|yes| REC["3-stage cut recovery<br/>spatial veto, direct lock,<br/>witness consensus / constellation rescue"]
    REC --> ID
```

</details>

<details>
<summary><b>🎛️ Profiles: which parts of the pipeline each one uses</b></summary>

<br>

| Profile | Passes | Association | Notes |
|---|---|---|---|
| `flagship` (default) | 2 | BoT-SORT + shared GMC | Full v5.0 stack, tracklet stitching on |
| `fast` | 2 | ByteTrack | Same two-pass pipeline with ByteTrack association |
| `online` | 1 | — | Single pass, zero delay |
| `legacy_v45` | — | TrackTrack-Fast | All v5.0 modules off |

</details>

<details>
<summary><b>📊 Results: tracking accuracy (click to expand)</b></summary>

<br>

Same detector (YOLOv8m FP16) for every tracker, RTX 3050 6 GB laptop GPU, TrackEval.

![DanceTrack HOTA](assets/dancetrack-hota.svg)

![DanceTrack ID switches](assets/dancetrack-idsw.svg)

![Cut-VOS HOTA](assets/cutvos-hota.svg)

| Benchmark | GlyphMotion v5.0 | BoT-SORT | BoT-SORT + OSNet |
|---|---|---|---|
| DanceTrack val, HOTA | 40.93 | 39.03 | **42.62** |
| DanceTrack val, ID switches | **2,815** (-22.1%) | 3,614 | n/a |
| Cut-VOS, target-filtered HOTA | **32.29** | 30.47 | 29.75 |

The external-ReID baseline (BoT-SORT + OSNet) still beats GlyphMotion on DanceTrack HOTA and IDF1.
The trade is memory: GlyphMotion gets close with no second network
(peak VRAM 139.98 MB vs 169.65 MB at batch 1 FP16).

</details>

<details>
<summary><b>⚡ Results: speed and video quality</b></summary>

<br>

![1080p FPS by profile](assets/fps-1080p.svg)

| Profile | Steady FPS | Wall FPS |
|---|---|---|
| legacy_v45 | 76.42 | 40.50 |
| online | 72.58 | 39.40 |
| fast | 53.34 | 32.82 |
| flagship | 52.06 | 32.23 |

Clean 4K run (8,008 frames, `hevc_nvenc` CQ 24): **97.45 VMAF-4K / 94.96 VMAF-NEG**,
SSIM 0.9702, 25.98 FPS combined 2-pass.

</details>

<details>
<summary><b>🧠 What's inside v5.0</b></summary>

<br>

- **Zero-extra-network ReID:** embeddings come straight from YOLOv8m's stride-8 P3 features
  (ROI-aligned, 768-dim) plus a 16-bin HSV cue.
- **Occlusion-aware association:** 5-slot occlusion-frozen prototype bank, Witness Gossip Graph
  for co-observation consensus, and Archipelago spatial partitioning with exact QUBO solving
  inside collision islands.
- **Hard-cut recovery:** 3-stage recovery (spatial cut veto, direct lock, witness consensus /
  constellation rescue) plus a 2-pass tracklet stitcher.
- **`recon.py` normalisation gate:** detects and fixes VFR, full-range pixel formats, wrong colour
  spaces, HDR and interlacing before any thread launches. (Private component, not in the public archive.)
- **Four CLI profiles:** `flagship` (default, 2-pass), `fast`, `online` (1-pass, zero delay), `legacy_v45`.
- **30 tests:** 6 engine, 8 production, 16 research.

**A note on HFDR:** v1 introduced High-Frequency Detail Reinjection (`Output = Processed + α × HF`).
In the v5.0 audit it turned out to inflate standard VMAF while hurting VMAF-NEG, PSNR and file size,
so it is **off by default** now and the old 99+ VMAF runs are retired.

</details>

<details>
<summary><b>📄 Research and papers</b></summary>

<br>

- Paper (v1, HFDR + NVENC pipeline) is under peer review at *Signal, Image and Video Processing*,
  co-authored with Sayan Sarkar and Dr. Kretika Goel.
- Preprint: [Research Square](https://doi.org/10.21203/rs.3.rs-9552341/v1)
- Code archive: [Zenodo](https://doi.org/10.5281/zenodo.20225681)

</details>

---

### [shitijhalder.in](https://shitijhalder.in)

Personal portfolio: web design, AI/ML projects, and visual storytelling.
Vanilla HTML/CSS/JS with a live moon phase calculator and a photography showcase.

### [ShutterBug](https://onehorizon.me/ShutterBug/)

Street and landscape photography shot exclusively on a phone. No DSLRs, no excuses.

---

<details>
<summary><b>🛠️ Skills</b></summary>

<br>

**Languages:** Python · JavaScript · HTML/CSS · Bash · C

**CV / ML:** YOLOv8 (Ultralytics) · ByteTrack · BoT-SORT · PyTorch · CUDA · OpenCV · FFmpeg

**Video:** HEVC/NVENC · libx264 · VMAF · FFprobe · VFR handling · async pipeline design

**Web:** Tailwind CSS · GitHub Pages · Cloudflare DNS · REST APIs

**Android:** Android SDK · NDK · ADB · custom ROM maintenance (Nothing Phone 3a)

**Tools:** VS Code · Git · Linux (Ubuntu 24.04) · Android Studio

</details>

<details>
<summary><b>💻 Hardware</b></summary>

<br>

Dell G15 5530 · Intel i5-13450HX · RTX 3050 6 GB · 16 GB DDR5 · Ubuntu 24.04

</details>