````markdown
# StyleFeatureEditor (SFE): Colab Setup & Usage Guide

**Note:** This guide assumes you have already run the environment setup cells (Ninja installation, repository cloning, and dependency installation).

## ⚠️ 3. Critical Manual Patches (Required)

### 1. Fix Datasets Module (`__init__.py`)
Create an empty `__init__.py` so the folder is treated as a package.

```bash
touch /content/StyleFeatureEditor/datasets/__init__.py
```

### 2. Update Model Methods
Replace `/content/StyleFeatureEditor/models/methods` with the custom version provided in the notebook.

### 3. Patch MTCNN Alignment (`align_trans.py`)
Replace the existing file at:
```
/content/StyleFeatureEditor/models/mtcnn/mtcnn_pytorch/src/align_trans.py
```

-----

## 💻 Usage & Examples

### 1. Basic Inference Setup

```python
from runners.simple_runner import SimpleRunner

runner = SimpleRunner(
    editor_ckpt_pth="pretrained_models/sfe_editor_light.pt"
)
```

### 2. Editing Directions

#### A. Text-Driven Editing (StyleCLIP)

```python
direction = "styleclip_global_face_face with purple hair_0.15"

runner.edit(
    orig_img_pth="input.jpg",
    editing_name=direction,
    edited_power=10,
    save_pth="output_purple.jpg",
    align=True
)
```

#### B. Pre-defined Attributes (InterfaceGAN)

```python
runner.edit(
    orig_img_pth="input.jpg",
    editing_name="Age",
    edited_power=-5.0,
    save_pth="output_young.jpg",
    align=True
)
```

#### C. Latent Exploration (GANSpace)

```python
runner.edit(
    orig_img_pth="input.jpg",
    editing_name="eye_openness",
    edited_power=3.0,
    save_pth="output_eyes.jpg",
    align=True
)
```

-----

### 3. Hair Masking Example

```python
runner.edit(
    orig_img_pth="input.jpg",
    editing_name="styleclip_global_face_face with afro hair_0.15",
    edited_power=10,
    save_pth="output_afro_masked.jpg",
    align=True,
    use_mask=True,
    mask_threshold=0.35
)
```
````

