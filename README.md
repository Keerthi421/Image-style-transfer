# Artistic Style Transfer with Stable Diffusion (Cog)

Easily turn your ordinary photos into stunning works of art with this tool! Powered by Stable Diffusion and Cog, this project lets you apply artistic styles—like those of famous painters such as Van Gogh—to your own images using just a simple text prompt.

---

## Example

Transform your image using this project! Below is a demonstration using local project files:

<div align="center" style="display: flex; gap: 40px;">
  <div style="text-align: center;">
    <img src="testimg.jpeg" alt="Input Photo" width="300">
    <p><b>Input Photo</b></p>
  </div>
  <div style="text-align: center;">
    <img src="output.png" alt="Stylized Output" width="300">
    <p><b>Stylized Output</b></p>
  </div>
</div>

---

## Getting Started

### 1. Install Cog

Make sure you have Python installed. Then, in your terminal, run:

```bash
pip install cog
```
Or, for isolated installs (recommended):
```bash
python -m pip install --user pipx
python -m pipx ensurepath
pipx install cog
```

_If you use pipx, restart your terminal for the new PATH to take effect._

---

### 2. Download Model Weights

Download the pre-trained weights required to run the style transfer model:

```bash
cog run script/download_weights
```
_If you see an error that 'cog' is not recognized, try:_
```bash
python -m cog run script/download_weights
```
_Or directly (last resort):_
```bash
python script/download_weights
```

---

### 3. Generate Stylized Images

Run the prediction command to transform an image (like the example above):

```bash
cog predict -i input_photo=@testimg.jpeg
```

Your output will be saved as `output.png` by default.

You can also use your own prompt and image:
```bash
cog predict -i prompt="Your chosen style here" -i image=@path/to/your/photo.jpg
```

---

## Notes
- Images in the example above (`testimg.jpeg` and `output.png`) are referenced directly from this project folder.
- The model works best with an NVIDIA GPU.
- For help or improvements, contributions are welcome!

---

## License
MIT

