# Bharatiya Antariksh Hackathon 2025 (ISRO): Team X86

Our idea presentation for **Problem Statement 12: Dual Image Super Resolution for High-Resolution Optical Satellite Imagery and its Blind Evaluation**.

**[View the presentation (PDF, 9 slides)](Bharatiya-Antariksh-Hackathon-2025.pdf)**

## Proposed approach

Two low-resolution satellite images of the same area, offset by subpixel shifts, are combined into one high-resolution image. The design combines FSRSI-style spectral handling with a Satlas-style multi-image architecture.

| Stage | Design |
|---|---|
| Input | Two low-resolution images with subpixel shifts |
| Encoder | Multi-scale CNN with 3D convolutions for spectral awareness |
| Fusion | Transformer blocks for cross-image alignment and attention |
| Decoder | Multi-scale upsampling with radiometric consistency |
| Loss | L1, perceptual (LPIPS) and no-reference quality metrics (NIQE, BRISQUE) |
| Training | Self-supervised, without high-resolution ground truth |
| Output | High-resolution image and a blind quality score |

Proposed stack: PyTorch, scikit-image, NumPy, ESRGAN, GDAL, and Sentinel-2 and NAIP imagery.

This repo holds the proposal only. The benchmark table on slide 5 comes from published work (cited there as `isi_28.01_12`) and is not a result of ours.

Related code: [satellite-tile-prep](https://github.com/RutuK2005/satellite-tile-prep), which prepares satellite scenes as super-resolution training data.

## Team X86

D Y Patil International University

- Rutuparn Kulkarni (team leader)
- Aryan Agrawal
- Ritesh Kurambhatti
