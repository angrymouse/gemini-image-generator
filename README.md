# Gemini Image Generator

A CLI tool for generating images using Google Gemini's image generation API (gemini-2.0-flash-preview-image-generation).

## Features

- **Text-to-image generation** - Create images from text descriptions
- **Image-to-image** - Use reference images for style guidance
- **Adjustable output dimensions** - 1K, 2K, or 4K resolution

## Installation

```bash
git clone https://github.com/angrymouse/gemini-image-generator.git
cd gemini-image-generator
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Setup

Set your Gemini API key:

```bash
export GEMINI_API_KEY='your-api-key'
```

Get your API key from [Google AI Studio](https://aistudio.google.com/apikey).

## Usage

### Basic text-to-image

```bash
python generate.py --prompt "A cat in space" --output cat.png
```

### Using a reference image

```bash
python generate.py --prompt "Same character but wearing a party hat" --reference character.png --output party.png
```

### Specify output size

```bash
python generate.py --prompt "Abstract art" --output art.png --size 2K
```

## Parameters

| Parameter     | Required | Description                                     |
| ------------- | -------- | ----------------------------------------------- |
| `--prompt`    | Yes      | Text prompt describing the image to generate    |
| `--output`    | Yes      | Output file path for the generated image        |
| `--reference` | No       | Reference image path for style/content guidance |
| `--size`      | No       | Output size: 1K, 2K, or 4K (default: 4K)        |

## Claude Code Skill

This can also be used as a Claude Code skill. Copy the contents to `~/.claude/skills/gemini-image-generator/` and Claude Code will be able to generate images for you.

## License

MIT
