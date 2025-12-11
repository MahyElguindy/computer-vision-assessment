# Image Generation Script

This project provides a simple interface for generating an output image using:
- An **input image path**
- A **pretrained model path**

## How It Works
The script loads your pretrained model, reads the input image, runs inference, and saves the generated output.

## Usage

### 1. Prepare Your Files
- Place your **input image** anywhere on your system.
- Download or provide your **pretrained model** (e.g., `.pth`, `.pt`, `.ckpt`).

### 2. Run the Script
Use the command below and replace the paths with your own:

```bash
python generate.py --img_path "/path/to/input.jpg" --model_path "/path/to/model.pth"
{\rtf1}