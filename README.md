 minshu vijay- 2025 may . 
 # Image Captioning & Visual Q&A with Moondream

A small Python script that uses the [Moondream](https://moondream.ai) vision-language API to analyze an image. It can:

- Generate a caption for an image
- Stream the caption token by token
- Answer questions about the image (visual Q&A)
- Stream the answer
- Detect objects in the image

## Requirements

- Python 3.8+
- A Moondream API key (get one from the [Moondream console](https://console.moondream.ai))

## Installation

```bash
pip install moondream pillow
```

## Setup

1. **Set your API key as an environment variable** (recommended over hardcoding it):

   **Windows (PowerShell)**
   ```powershell
   setx MOONDREAM_API_KEY "your_api_key_here"
   ```

   **macOS / Linux**
   ```bash
   export MOONDREAM_API_KEY="your_api_key_here"
   ```

2. In the script, load the key from the environment:

   ```python
   import os
   model = md.vl(api_key=os.environ["MOONDREAM_API_KEY"])
   ```

3. Update the image path to point to your own image:

   ```python
   image = Image.open(r"F:\major project final\image dataset seq\828.jpg")
   ```

## Usage

Run the script:

```bash
python main.py
```

### Example output

```
Caption: <generated caption>

Streamed caption: <caption printed progressively>

Answer: <answer to "What's in this image?">

Streamed answer: <answer printed progressively>
```

## How it works

| Step | Method | Description |
|------|--------|-------------|
| 1 | `model.encode_image(image)` | Encodes the image once so it can be reused across multiple calls |
| 2 | `model.caption(encoded_image)` | Returns a caption (`length` can be `"short"` or `"normal"`) |
| 3 | `model.caption(..., stream=True)` | Streams the caption in chunks |
| 4 | `model.query(encoded_image, question)` | Answers a natural-language question about the image |
| 5 | `model.query(..., stream=True)` | Streams the answer in chunks |
| 6 | `model.detect(image, 'subject')` | Detects objects matching the given label (change `'subject'` to what you want to find) |


