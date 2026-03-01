# ChromaCGAN - Black & White Image Colorization GAN

This is a complete full-stack project for colorizing grayscale images using a **Conditional Generative Adversarial Network (cGAN / Pix2Pix)** implemented in PyTorch. 

The application provides a polished web interface (HTML/CSS/JS) to upload black and white images and view the colorized results, backed by a FastAPI server that manages the model inference and an SQLite database tracking processing history.

## Table of Contents
- [Architecture](#architecture)
- [How to Run Locally (VS Code)](#how-to-run-locally-vs-code)
- [Training the Model](#training-the-model)
- [Google Colab Instructions](#google-colab-instructions)
- [Expected Deployment Options](#expected-deployment-options)
- [Future Improvements & Metrics](#future-improvements--metrics)

---

## Architecture
- **Backend Framework**: FastAPI (Python)
- **Database**: SQLite (SQLAlchemy ORM)
- **Deep Learning Framework**: PyTorch
- **GAN Architecture**: Pix2Pix
  - **Generator**: U-Net architecture with skip connections.
  - **Discriminator**: PatchGAN architecture.
  - **Losses**: Binary Cross-Entropy (Adversarial) + L1 Loss (Reconstruction).
- **Frontend**: Pure HTML5, CSS3 (Glassmorphism, animations), Vanilla JavaScript.

---

## How to Run Locally (VS Code)

### Prerequisites
- Python 3.9+ installed.

### 1. Setup Environment
Open terminal in VS Code and navigate to the `backend` folder:
```bash
cd "backend"
# Create virtual environment (optional but recommended)
python -m venv venv

# Activate venv on Windows:
.\venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### 2. Start the FastAPI System
Run the server using uvicorn:
```bash
uvicorn app:app --reload
```
The server will start at `http://127.0.0.1:8000`. 
**Note:** The server natively serves your `frontend` statically on the `/app/` route!

### 3. Open the Frontend
Visit the app in your browser at:
**[http://127.0.0.1:8000/app/index.html](http://127.0.0.1:8000/app/index.html)**

*Wait, no model weights?*
If you haven't trained the network yet, `app.py` has a safe fallback that allows the model to initialize with random weights. The colorization result will look like noisy abstract art until you train the generator!

---

## Training the Model

The model code is self-contained in `backend/model.py` and `backend/train.py`.

1. **Get a Dataset**: 
   - A good starter is the COCO dataset or Landscape Pictures.
   - [Kaggle Link: Landscape Pictures](https://www.kaggle.com/datasets/arnaud58/landscape-pictures)
   - Download the images and place them in: `backend/dataset/train`
2. **Run Training**:
   ```bash
   cd backend
   python train.py
   ```
3. **Save Weights**: The script automatically saves `gen.pth.tar` after a few epochs. Make sure this file remains in the `backend/` folder when you launch `uvicorn app:app`.

---

## Google Colab Instructions

Training a GAN locally without a GPU takes forever. You can easily train this model on Google Colab:

1. Upload `model.py` and `train.py` to your Drive/Colab env.
2. In Colab, run:
   ```python
   # Cell 1
   !pip install torch torchvision tqdm pillow
   ```
   ```python
   # Cell 2: Download Dataset
   !wget [DATASET_ZIP_URL]
   !unzip [DATASET_ZIP] -d dataset/train
   ```
   ```python
   # Cell 3: Run Training
   !python train.py
   ```
3. After training finishes, download `gen.pth.tar` from Colab and place it in your local `backend` directory.

---

## Expected Deployment Options

- **Render / Railway**: 
  - Host the FastAPI server easily by linking your GitHub repo.
  - Set the Build Command: `pip install -r backend/requirements.txt`
  - Set the Start Command: `cd backend && uvicorn app:app --host 0.0.0.0 --port $PORT`
  - **Important:** Deep Learning models require significant RAM (minimum 1GB-2GB). Standard free tiers might struggle. You could switch to CPU-only PyTorch in `requirements.txt` to save space.

## Future Improvements & Metrics
- **Metrics**: Implement PSNR (Peak Signal-to-Noise Ratio) and SSIM (Structural Similarity Index) to numerically evaluate the colorization quality.
- **WGAN-GP**: Replace basic BCE loss with Wasserstein Loss + Gradient Penalty to stabilize long training sessions.
- **Larger Model**: Increase the capacity of the U-Net filters for higher resolution images.

Enjoy bringing color to the past! 🎨
"# image-colorization" 
"# image-colorization" 
