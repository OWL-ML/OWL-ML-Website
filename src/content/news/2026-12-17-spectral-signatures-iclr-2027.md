---
date: 2026-12-17
type: paper
title: "Spectral Signatures of Memorization Basins in Diffusion Trajectories got accepted at ICLR 2027"
paper: jaziri2026spectral
---
Our paper "[Spectral Signatures of Memorization Basins in Diffusion Trajectories](https://arxiv.org/abs/2611.01775)" has been accepted for publication at the [Fifteenth International Conference on Learning Representations: ICLR 2027](https://iclr.cc/Conferences/2027). It will be presented at the conference at the end of April. Congratulations to first author Achref Jaziri and all co-authors!

In the paper, we take a geometric look at memorization in diffusion models, that is, their tendency to reproduce individual examples from their training data. Once a denoising trajectory enters a so-called basin of memorization, it ends up reproducing a memorized example. We find that entering such a basin leaves a characteristic signature in the local spectrum of the model's function geometry: a single dominant singular mode emerges, followed by a sharp spectral recovery. This signature appears both along denoising trajectories during generation and over the course of training. We use it to intervene on memorization: to suppress it during training, and, at inference, to detect trajectories that head into a basin and steer them away, including in large-scale text-to-image models.

For more information, [read the full paper](https://arxiv.org/abs/2611.01775).
