= Stable Audio Offline Interface – User Guide =

== Overview ==
This interface provides an offline audio generation tool using Stability AI’s open-source diffusion model. Prompts and/or audio files can be used to condition the generation, with full parameter control and preview/download functionality.

== Features Overview ==

=== Model Management ===
==== Checkpoint Selector ====
* Choose from available model checkpoints in the `models/` folder.
* Each entry must include:
** A `.ckpt` file  
** A corresponding `model_config.json`
* Loading a model may take several minutes, depending on its size.
* Some fine-tuned models have a “small” version for quicker testing.  
* Example: `stabilityai__stable-audio-open-1.0/stable-audio.ckpt`

==== Status Display ====
* Shows:
** Model name  
** Sample rate  
** Active hardware device (CPU, CUDA, MPS)

=== Device ===
* '''Device:''' Indicates the active compute device (CUDA, MPS, or CPU).  
* '''Device Usage Percentage:''' Displays current resource usage of the selected device.

=== Prompt Controls ===
==== Prompt Input ====
* Multi-line textbox, one prompt per line – each line generates one audio file.  
* Prompts serve as positive conditioning text.  
* '''Recommended:''' Describe content, style, and tempo.  
* Example: “glitchy IDM with bitcrush textures, 100 BPM”

==== Preset Selector ====
Automatically fills the prompt box with one of the following presets:
* Ambient  
* Tech House Loop  
* Lofi Beat  
* Glitchy IDM  
* Modular Synth

==== Negative Prompt ====
* Optional textbox to suppress unwanted content (e.g., “no vocals”, “no drums”).  
* '''Warning:''' If the model does not support negative prompts, generation will retry without them.

=== Generation Parameters ===
{| class="wikitable"
! Parameter
! Description
! Range
! Recommended
|-
| '''Start (s)'''
| Start time (in seconds) when using audio conditioning
| 0–59
| 0
|-
| '''Duration (s)'''
| Length of generated audio
| 1–60
| ≤ 60 (longer may cause instability)
|-
| '''Steps'''
| Number of denoising diffusion iterations
| 20–250
| 80–120
|-
| '''CFG Scale'''
| Prompt guidance strength
| 1–12
| 6–9
|-
| '''Sampler'''
| Diffusion sampler algorithm
| See GUI
| dpmpp-3m-sde (default, stable)
|-
| '''Sigma Min'''
| Minimum noise level
| 0.0–1.0
| 0.3
|-
| '''Sigma Max'''
| Maximum noise level
| 0.0–1000.0
| 400–600
|-
| '''Sample Rate (Hz)'''
| Output sample rate
| 16 000–44 100
| 44 100
|}

==== Steps (Sampling Steps) ====
;What it is
: The number of denoising iterations the model runs through, from pure noise to final audio.
;How it affects results
: *More steps* → finer, smoother audio with richer detail (longer generation times).  
  *Fewer steps* → faster output but potentially rougher, less coherent sound.

==== CFG Scale (Classifier-Free Guidance Scale) ====
;What it is
: A multiplier steering the model’s denoising toward your text prompt versus its own learned “free” noise.
;How it affects results
: *Higher CFG* → audio more closely matches your prompt (may sound forced or artifact-prone).  
  *Lower CFG* → more creative or unexpected variations (may drift from intended content).

==== Sigma Values Explanation ====
;High σ<sub>min</sub>
: Softens sharp details, adds background noise → smoother but less crisp; reduces artifacts like crackles.
;Low σ<sub>min</sub>
: Strips residual noise → very sharp transients (e.g., drum hits), but risk of “ringing” artifacts.
;High σ<sub>max</sub>
: More randomness at start → diverse, unpredictable content; too high may add hiss or tonal instability.
;Low σ<sub>max</sub>
: Less randomness → safe, predictable, sticks to prompt; too low may sound over-smooth.

Most UIs default to σ<sub>min</sub> = 0.03 and σ<sub>max</sub> = 500, balancing fidelity and variety. Experiment by adjusting σ<sub>max</sub> toward 200 for predictability or toward 600 for creativity.

== Audio Conditioning ==
=== Upload Audio ===
* Accepts only `.wav` files (mono or stereo).
* Combined with prompt when '''Audio Mix''' > 0.

=== Audio Mix ===
* Mix ratio of prompt vs. audio conditioning.  
* 0.1 = audio only; 10.0 = prompt only.  
* '''Recommended:''' 1–5

=== Style Transfer Checkbox ===
* If selected, uploaded audio’s melody will guide generation per your prompt.

=== Init Noise Level ===
* Controls influence of uploaded audio on output.  
* 0.1 = almost no influence; 5 = full influence.  
* '''Recommended:''' 3

== Execution & Output ==
* '''Generate Button:''' Executes prompt-based audio generation.  
* '''Audio Previews:''' Up to 3 players for most recent outputs.  
* '''ZIP Download:''' Packages all `.wav` results into a ZIP archive.  
* '''Prompt History:''' Lists past prompts and durations.

== Folder Structure Requirements ==
* Place checkpoints in `models/{model_name}/`, including:
** `model_config.json`  
** `{model_name}.ckpt`
* Place local T5 encoder components in `encoders/` directory:
** Must include tokenizer and encoder modules  
** Imported via `from encoders import tokenizer, encoder`

== Best Practices ==
* Use structured prompts: style + content + tempo.  
* Limit durations to ≤ 60 seconds.  
* Begin with defaults; tweak advanced settings later.  
* Use 44 100 Hz sample rate for final renders, lower for quick previews.
