# Attention Is All You Need — A Comprehensive Mathematical Study

## Overview

This project provides a comprehensive, intuitive, and mathematically rigorous explanation of the Transformer architecture introduced in the 2017 paper [Attention Is All You Need](https://arxiv.org/abs/1706.03762) by Vaswani et al.

The primary objective is to bridge the gap between theoretical understanding and mathematical implementation. Rather than simply presenting equations, this project investigates:

- Why each architectural component was introduced.
- What problems each component addresses.
- How mathematical equations are derived.
- How information flows throughout the architecture.
- How the model learns through backpropagation and optimization.

## Project Structure

The study is organized into six progressive lectures:

### Lecture 1 — Embeddings and Positional Encoding

- Token embeddings and vector representations.
- Mathematical foundations of positional encoding.
- Sinusoidal functions and their properties.
- Relative and absolute positional information.
- Permutation equivariance.

### Lecture 2 — Scaled Dot-Product Attention

- Query, Key, and Value projection matrices.
- Dot-product compatibility functions.
- Mathematical reasoning behind attention scaling.
- Variance and softmax saturation.
- Softmax derivatives and Jacobian matrices.
- Numerical attention calculations.

### Lecture 3 — Multi-Head Attention

- Limitations of single-head attention.
- Independent representation subspaces.
- Head concatenation and output projection.
- Parameter count and computational complexity.
- Mathematical and numerical examples.

### Lecture 4 — Transformer Encoder

- **Residual Connections**
  - Residual learning and identity mappings.
  - Vanishing gradients and gradient propagation.
  - Mathematical properties of residual connections.
- **Layer Normalization**
  - Mean, variance, and standardization.
  - Learnable scaling and shifting parameters.
  - Detailed gradient and Jacobian derivations.
- **Feed-Forward Networks**
  - Linear and nonlinear transformations.
  - ReLU activation and its mathematical properties.
  - Dimensional expansion and contraction.
  - Feature transformation and expressive capacity.

### Lecture 5 — Transformer Decoder

- Autoregressive token generation.
- Shifted target sequences.
- Masked multi-head self-attention.
- Encoder-decoder cross-attention.
- Vocabulary projection and output softmax.
- Weight tying.
- Teacher forcing and inference.
- Complete numerical forward propagation.

### Lecture 6 — Backpropagation and Optimization

- Cross-entropy and negative log-likelihood.
- Chain rule and matrix differentiation.
- Backpropagation through:
  - Vocabulary projection.
  - Layer normalization.
  - Residual connections.
  - Feed-forward networks.
  - Scaled dot-product attention.
  - Multi-head attention.
  - Encoder and decoder layers.
  - Embedding matrices.
- Gradient descent and Adam optimizer.
- Learning-rate scheduling and warmup.
- Dropout and label smoothing.
- Numerical gradient verification.


## Project Objectives

- Develop a deep mathematical understanding of the original Transformer architecture.
- Understand the reasoning behind its architectural decisions.
- Reconstruct the Transformer without relying on high-level deep learning frameworks.
- Understand how gradients propagate throughout the entire architecture.
- Establish a strong foundation for studying modern Large Language Models (LLMs), architectural improvements, and optimization techniques.


## Reference

Vaswani, A., et al. (2017). *Attention Is All You Need*. Advances in Neural Information Processing Systems (NeurIPS).

- **Original Paper:** https://arxiv.org/abs/1706.03762

---

The ultimate goal of this project is not simply to explain **how Transformers work**, but to develop a fundamental understanding of **why they work**, through mathematical reasoning, architectural analysis, and implementation from scratch.
