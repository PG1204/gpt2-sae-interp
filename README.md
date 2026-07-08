# GPT-2 Sparse Autoencoder Interpretability

Training a sparse autoencoder on GPT-2 small's residual stream to extract 
and interpret internal features. Work in progress.

## Approach

- Model: GPT-2 small (124M params)
- Target layer: Layer 6 residual stream
- SAE variant: TopK (k=32), 8x expansion
- Dataset: WikiText-103

## Status

In progress

## References

- Anthropic, "Towards Monosemanticity" (2023)
- Anthropic, "Scaling Monosemanticity" (2024)
- Neel Nanda's mechanistic interpretability tutorials