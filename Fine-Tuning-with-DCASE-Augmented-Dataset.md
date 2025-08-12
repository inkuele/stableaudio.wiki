# Fine-tuning Stable Audio Open with DCASE Task 7 Ambient Dataset

This page documents the **dataset preparation** and **training** steps for fine-tuning Stable Audio Open using the **DCASE Task 7 (2024) Open-Source** audio-caption dataset plus augmentations.

---

## 1️⃣ Dataset Preparation

### Step 1 – Download the Original DCASE Data
We are using the **Open-Source** portion of **DCASE 2024 Task 7**:

- **Zenodo link:** [https://zenodo.org/records/15630417](https://zenodo.org/records/15630417)  
- Download both **development** (`dev_*.wav`) and **evaluation** (`eval_*.wav`) sets:
```bash
wget https://zenodo.org/records/15630417/files/DCASE-TASK7-2024-Open-Source.zip
unzip DCASE-TASK7-2024-Open-Source.zip
```
- Each file is:  
  - Mono  
  - 32 kHz sample rate  
  - 32-bit float PCM  
  - Duration: 4 seconds  
- The dataset includes a `caption.csv` file with columns:  
```
file,caption dev_001.wav,a buzzer is ringing with water in the background ...
```


### Step 2 – Augment the Dataset
We convert all audio to Stable Audio Open’s format and extend total duration to ~2 h using our **augmentation script**.

The script:
- Converts audio → **44.1 kHz, stereo, 16-bit**, peak-normalized to −1 dBFS  
- Generates subtle augmentation variants (reverb, pitch shift, tempo change, lowpass/highpass)  
- Writes a **new `metadata.csv`** containing original and augmented file paths + captions  

**Script location in repo:**  
```training_scripts/build_dataset_auto.py```

**To convert audio file we need the command line software sox:**  
```bash
sudo apt install sox
```

**Example run:**
```bash
python scripts/build_dataset_auto.py \
  --raw_dir /ABS/PATH/to/original_wavs \
  --caption_csv /ABS/PATH/to/caption.csv \
  --out_root /ABS/PATH/to/output_dataset \
  --target_minutes 120 \
  --max_variants_per_file 19
```
in our case:
```bash
mkdir output_dataset

python scripts/build_dataset_auto.py \
  --raw_dir dev/audio/ \
  --caption_csv dev/caption.csv \
  --out_root output_dataset \
  --target_minutes 120 \
  --max_variants_per_file 19
```

**Output folder structure:**
```
output_dataset/
  audio/
    dev_001_44k16.wav
    dev_001_44k16_reverb.wav
    ...
  metadata.csv
  logs/
    sox_commands.txt
```

## 2️⃣ Training with Stable Audio Open

We fine-tune using stability-ai/stable-audio-tools.

### Step 1 – Environment Setup

Python version: 3.10 or 3.11 (3.8 will fail)

```bash
python3.10 -m venv venv
source venv/bin/activate
git clone https://github.com/Stability-AI/stable-audio-tools.git
cd stable-audio-tools
pip install -e .
```

### Step 2 – Training Config

Create a config file, e.g.:
```bash
configs/train/dcase_finetune.yaml
```

```yaml
data:
  train_path: /ABS/PATH/to/output_dataset/metadata.csv
  audio_dir: /ABS/PATH/to/output_dataset/audio
  sample_rate: 44100
  duration: 4.0
  channels: 2
  text_key: caption
  file_key: file

model:
  pretrained_model_path: /ABS/PATH/to/stable-audio-open-1.0

train:
  output_dir: /ABS/PATH/to/output_checkpoints
  batch_size: 2
  grad_accum_steps: 4
  learning_rate: 5.0e-5
  max_steps: 2000
  save_interval: 500
```

### Step 3 – Launch Training

```bash
python -m train --config configs/train/dcase_finetune.yaml
```

Adjust batch_size and grad_accum_steps to fit your GPU memory.

### Step 4 – Test the Model

After training:

```bash
python scripts/generate.py \
  --model_path /ABS/PATH/to/output_checkpoints/step_2000.pt \
  --prompt "a busy street with birds in the background"

```
