# Stable Audio Offline Interface – User Guide

## Overview
This interface provides an offline audio generation tool using Stability AI’s open-source diffusion model. Prompts and/or audio files can be used to condition the generation, with full parameter control and preview/download functionality.

## Features Overview

### Model Management

#### Checkpoint Selector
- Choose from available model checkpoints in the `models/` folder.  
- Each entry must include:
  - A `.ckpt` file  
  - A corresponding `model_config.json`  
- Loading a model may take several minutes, depending on its size.  
- Some fine-tuned models have a **small** version for quicker testing.  
- **Example:** `stabilityai__stable-audio-open-1.0/stable-audio.ckpt`

#### Status Display
- Shows:
  - Model name  
  - Sample rate  
  - Active hardware device (CPU, CUDA, MPS)

### Device
- **Device:** Indicates the active compute device (CUDA, MPS, or CPU).  
- **Device Usage Percentage:** Displays current resource usage of the selected device.

### Prompt Controls

#### Prompt Input
- Multi-line textbox, one prompt per line (each line → one audio file).  
- Prompts serve as positive conditioning text.  
- **Recommended:** Describe content, style, and tempo.  
- **Example:** `glitchy IDM with bitcrush textures, 100 BPM`

#### Preset Selector
Automatically fills the prompt box with one of:
- Ambient  
- Tech House Loop  
- Lofi Beat  
- Glitchy IDM  
- Modular Synth

#### Negative Prompt
- Optional textbox to suppress unwanted content (e.g., “no vocals”, “no drums”).  
- **Warning:** If the model doesn’t support negative prompts, generation will retry without them.

### Generation Parameters

| Parameter           | Description                                               | Range           | Recommended             |
|---------------------|-----------------------------------------------------------|-----------------|-------------------------|
| **Start (s)**       | Start time (in seconds) when using audio conditioning     | 0–59            | 0                       |
| **Duration (s)**    | Length of generated audio                                 | 1–60            | ≤ 60 (longer = instability) |
| **Steps**           | Number of denoising diffusion iterations                  | 20–250          | 80–120                  |
| **CFG Scale**       | Prompt guidance strength                                  | 1–12            | 6–9                     |
| **Sampler**         | Diffusion sampler algorithm                               | See GUI         | dpmpp-3m-sde (default)  |
| **Sigma Min**       | Minimum noise level                                       | 0.0–1.0         | 0.3                     |
| **Sigma Max**       | Maximum noise level                                       | 0.0–1000.0      | 400–600                 |
| **Sample Rate (Hz)**| Output sample rate                                        | 16000–44100     | 44100                   |

#### Steps (Sampling Steps)
**What it is:**  
The number of denoising iterations the model runs through, from pure noise to final audio.

**How it affects results:**  
- More steps → finer, smoother audio (longer generation times).  
- Fewer steps → faster output but potentially rougher sound.

#### CFG Scale (Classifier-Free Guidance Scale)
**What it is:**  
A multiplier steering the model’s denoising toward your text prompt versus its own learned “free” noise.

**How it affects results:**  
- Higher CFG → audio more closely matches your prompt (may sound forced or artifact-prone).  
- Lower CFG → more creative/varied results (may drift from your intent).

#### Sigma Values Explanation
- **High σ<sub>min</sub>:** Softens details, adds background noise → smoother but less crisp; reduces artifacts.  
- **Low σ<sub>min</sub>:** Strips residual noise → sharp transients; risk of “ringing” artifacts.  
- **High σ<sub>max</sub>:** More randomness → diverse, unpredictable audio; too high may add hiss.  
- **Low σ<sub>max</sub>:** Less randomness → safe, predictable audio; too low may over-smooth.

> **Tip:** Defaults of σ<sub>min</sub>=0.03 & σ<sub>max</sub>=500 balance fidelity and variety. Try σ<sub>max</sub>=200 for predictability or 600 for creativity.

## Audio Conditioning

### Upload Audio
- Accepts only `.wav` files (mono or stereo).  
- Combined with prompt when **Audio Mix** > 0.

### Audio Mix
- Mix ratio of prompt vs. audio conditioning.  
- 0.1 = audio only; 10.0 = prompt only.  
- **Recommended:** 1–5

### Style Transfer Checkbox
- If selected, uploaded audio’s melody will guide generation per your prompt.

### Init Noise Level
- Controls influence of uploaded audio on output.  
- 0.1 = almost no influence; 5 = full influence.  
- **Recommended:** 3

## Execution & Output
- **Generate Button:** Executes prompt-based audio generation.  
- **Audio Previews:** Up to 3 players for recent outputs.  
- **ZIP Download:** Packages all `.wav` results into a ZIP.  
- **Prompt History:** Lists past prompts and durations.

## Folder Structure Requirements
- `models/{model_name}/` must contain:
  - `model_config.json`  
  - `{model_name}.ckpt`  
- `encoders/` directory must include T5 tokenizer & encoder modules.  
  ```python
  from encoders import tokenizer, encoder

## Best Practices

- Use structured prompts: style + content + tempo.
- Limit durations to ≤ 60 sec.
- Start with defaults; tweak advanced settings later.
- Use 44100 Hz for final renders; lower rates for quick previews.
