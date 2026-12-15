# EVY Systems

**AI vision and robotic-arm system that removes non-compostable items from restaurant plate waste.**

Returned plates are dumped onto a platform, a top-down camera photographs the waste, a segmentation model finds everything that isn't compostable (cutlery, plastic, foil, packaging), and a robotic arm pulls it out. What's left is clean organics.

> Source code is private. This repo is a project overview. Code walkthroughs available on request.

---

## How it works

```mermaid
flowchart LR
    A[Plate waste dumped<br/>on platform] --> B[Top-down camera]
    B --> C[Segmentation model<br/>finds non-compostables]
    C --> D[Pick targets<br/>sent to arm]
    D --> E[Robotic arm<br/>removes items]
    E --> F[Clean organics]
    E --> G[Non-compostables]
```

## What I've built

- Python computer-vision package with dataset adapters, a unified label format, and 168 unit tests
- Zero-shot detection with Grounding DINO + SAM through Hugging Face `transformers`
- Recall-first evaluation tool that scores non-food recall at a fixed false-alarm budget, including on categories held out of training
- Synthetic training data pipeline that composites litter onto meal photos, with plate-grouped train, validation and test splits
- Fine-tuned RF-DETR-Seg transformer segmentation model in PyTorch
- Fixed a post-processing bug that assigned multiple classes per detection, cutting spurious detections by 87%
- License audit of every model and dataset for commercial use

## Tech stack

| Area | Tools |
|---|---|
| Models | RF-DETR-Seg, Grounding DINO, SAM |
| Frameworks | PyTorch, Hugging Face `transformers` |
| Language | Python 3.11 |
| Testing | pytest |
| Hardware (planned) | Top-down camera rig, robotic arm, FPGA inference |

## Status

| Phase | Focus | Status |
|---|---|---|
| 1 | Vision model | In progress |
| 2 | Capture rig and real plate data | Next |
| 3 | Arm integration and first prototype | Planned |

## Team

- **Vision & software:** [plouS1](https://github.com/plouS1)
- **Mechanical & robotic arm:** co-founder

Stevens Institute of Technology · Hoboken, NJ
