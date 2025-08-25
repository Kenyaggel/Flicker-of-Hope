# Flicker of Hope (FoH): Examining the Impact of Animated Diffusion on Adversarial Patch Vulnerability

## Overview

Flicker of Hope (FoH) introduces a novel, model-agnostic defense mechanism against adversarial patch attacks on object detection systems.  
Unlike traditional defenses that directly attempt to neutralize or detect the adversarial patch, FoH leverages diffusion-based Image-to-Video (I2V) models to animate the adversarial input image. By converting the static adversarial image into a short video and selecting an appropriate frame, the effectiveness of the patch is significantly reduced — all without modifying or retraining the detector itself.  

This approach represents a new direction in adversarial defense research, demonstrating that temporal dynamics can be exploited to weaken static patch attacks.

---

## Core Contributions

- First to propose the use of animated diffusion (Image-to-Video models) as a defense against adversarial patches.  
- Works with existing detectors (e.g., Faster R-CNN) without retraining or fine-tuning.  
- Uses Stable Video Diffusion (SVD) to generate short video sequences from static inputs.  
- Demonstrated significant resilience gains against strong disappearance and illusion patch attacks.  
- While current implementations are computationally heavy, ongoing improvements in I2V models point toward real-time feasibility.  

---

## Methodology

1. Input transformation: a static adversarial image xi is passed through a Stable Video Diffusion (SVD) model.  
2. Video generation: the model outputs a short animated sequence Ai = SVD(xi).  
3. Frame selection: a single frame (e.g., the 5th frame) is selected, where the patch’s adversarial effect is weakened.  
4. Detection: the chosen frame is passed into the object detector, producing predictions less affected by the adversarial patch.  

### Architecture

[Static Image xi] → [Stable Video Diffusion (I2V)] → [Selected Frame fAi] → [Object Detector] → [Predictions]

## Experimental Setup

- Dataset: MSCOCO subset (400 resized images at 576×1024 resolution)  
- Adversarial Patch: DPatch (Disappearance and Illusion variants)  
- Detector: Faster R-CNN  
- Defense Baseline: Segment and Complete (SAC)  
- Hardware: NVIDIA RTX 6000 Ada GPU  

---

## Results Summary

| Method        | Clean | Disappearance (Adv.) | Illusion (Adv.) |
|---------------|-------|-----------------------|-----------------|
| Baseline      | 0.391 | 0.140                 | 0.131           |
| SAC           | 0.389 | 0.179                 | 0.135           |
| FoH (Ours)    | 0.307 | 0.227                 | 0.234           |

- FoH significantly outperforms SAC, especially under illusion attacks (p < 1e-19).  
- Inference cost: SAC adds +77 ms per image; FoH adds +36 seconds (due to diffusion overhead).  

---

## Future Directions

- Replace Stable Video Diffusion with lighter I2V models for real-time defense.  
- Explore temporal attention mechanisms across generated frames to further enhance robustness.  
- Combine FoH with segmentation-based defenses for layered protection.  

