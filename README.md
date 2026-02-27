# SAIL

A better instruction following video generation model based on the anti-drifting sampling strategy from the [FramePack](https://github.com/lllyasviel/FramePack).

## Overview

1. **GPT-based prompt decomposition** — decomposes a complex video prompt into atomic action segments using OpenAI's API.
2. **First-to-last image anchoring** — generates video that transitions between a start image and an end image (generated or provided), using both as anchors during diffusion.

## Key Scripts

### `test_generation_gpt_gen.py`

Core generation script. Wraps the FramePack diffusion pipeline into a `FirstToLastVideoGenerator` class.

**Usage:**
```bash
python test_generation_gpt_gen.py \
    --prompt "A person walks to a table and picks up a cup" \
    --image ./test_img/test_1.png \
    --seed 31337 \
    --steps 25 \
    --seconds_per_segment 3
```

### `evaluation_vbench.py`

Batch evaluation script for running `test_generation_gpt_gen.py` over a list of prompts.

**Usage:**
```bash
python evaluation_vbench.py \
    --prompt_file prompts.txt \
    --output_json evaluation_results.json \
    --steps 25 \
    --gs 10.0 \
    --range 10
```

## Acknowledgments

Built on top of [FramePack](https://github.com/lllyasviel/FramePack) by Lvmin Zhang et al.
