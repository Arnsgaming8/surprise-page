# AI Image Generator - SDXL in Browser

A fully client-side AI image generator that runs Stable Diffusion XL (SDXL) directly in your browser using WebGPU and Transformers.js.

## 🌟 Features

- **Real AI Generation**: Uses SDXL/SD 2.1 models running locally in the browser
- **No API Keys Required**: Everything runs client-side after initial model download
- **WebGPU Accelerated**: Fast inference on compatible browsers
- **Privacy Focused**: Images are generated locally, nothing is sent to servers
- **Fallback Mode**: Procedural generator included for browsers without WebGPU

## 🚀 Quick Start

1. Open `index.html` in a modern browser (Chrome 113+, Edge 113+)
2. Wait for the model to download (~2-3GB, cached after first run)
3. Enter your prompt and click Generate

## 📋 Requirements

- Chrome 113+ or Edge 113+ (WebGPU required)
- 8GB+ RAM recommended
- Modern GPU with WebGPU support

## 🔧 GitHub Pages Deployment

1. Create a new repository on GitHub
2. Push these files:
   ```bash
   git init
   git add index.html README.md
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/ai-image-generator.git
   git push -u origin main
   ```

3. Go to **Settings → Pages** on your repository
4. Under "Build and deployment", select **Deploy from a branch**
5. Choose `main` branch and `/ (root)` folder
6. Click **Save**

Your site will be live at: `https://yourusername.github.io/ai-image-generator/`

## ⚠️ Known Limitations

- SDXL model may be too large for some browsers (falls back to SD 2.1)
- First visit requires downloading ~2-3GB of model files
- May not work on devices without WebGPU support
- Generation speed depends on your GPU

## 📝 License

MIT License - Feel free to use and modify!