# TP06 — Transformer Networks

PyTorch implementation of a Transformer encoder-decoder model for English → French translation.

## Overview

The model takes an English sentence as input and generates a French translation token by token using an encoder-decoder structure with multi-head self-attention.

## Features

- Sinusoidal positional encoding
- Separate encoder and decoder depth (`num_encoder_layers` / `num_decoder_layers`)
- Causal masking for autoregressive decoding
- Padding mask support for variable-length sequences
- Autoregressive inference from a single English sentence

## Acknowledgements

Thank you to Professor Pierre Wolinski for this very interesting lab during the Deep Learning course in the second semester of the third year DL IASO.