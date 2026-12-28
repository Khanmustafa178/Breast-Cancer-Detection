markdown
# Breast Cancer Detection

Image-classification experiments for breast cancer detection using custom convolutional neural networks (CNNs) and pretrained transfer-learning backbones in Python.

## Overview

The notebook `Breast_Cancer_detection_code.ipynb` organizes an end-to-end experimental workflow for binary image classification:

- Loads class-labeled breast imaging files from disk using directory-based labels.
- Preprocesses and augments images before feeding them into custom CNN and pretrained architectures.
- Trains and compares model variants on validation data to evaluate classification behavior across architectures.

## Dataset

The dataset is not uploaded to this repository because medical image archives are large and governed by their source terms. Download the dataset directly from the `jpeg` directory on Kaggle [0.1.4]:

- **CBIS-DDSM: Breast Cancer Image Dataset (Kaggle)** — `https://www.kaggle.com/datasets/awsaf49/cbis-ddsm-breast-cancer-image-dataset?select=jpeg`

### Option 1: Download in the Browser

1. Open the Kaggle dataset link above and sign in to your Kaggle account.
2. Download the archive (or navigate to the `jpeg` folder) and extract it locally.

### Option 2: Download with the Kaggle CLI

1. Install the Kaggle CLI if you do not already have it:

   ```bash
   pip install kaggle
Use code with caution.
2. Place your Kaggle API credentials (kaggle.json, generated from your Kaggle account settings) in ~/.kaggle/kaggle.json on Linux/macOS or %USERPROFILE%\.kaggle\kaggle.json on Windows.
3. Download and unzip the dataset into data/:bash
kaggle datasets download -d awsaf49/cbis-ddsm-breast-cancer-image-dataset -p data --unzip
Use code with caution.

Expected Directory Structure

After downloading and extracting, arrange the images into separate class subfolders under data/Original Dataset/ so the notebook's directory loader maps each folder name to a class label:
Show Code
Download diagram SVG
The data/ directory is ignored by Git so raw image files and extracted archives are not committed accidentally.

Setup and Usage

1. Install Python (3.9 or newer recommended) and create a virtual environment so project dependencies stay isolated:bash
python -m venv .venv
source .venv/bin/activate        # On Windows: .venv\Scripts\activate
Use code with caution.
2. Install the packages listed in requirements.txt (including Jupyter):bash
pip install -r requirements.txt
Use code with caution.
3. Place the extracted class-labeled folders inside data/Original Dataset/ using the layout shown above.
4. Start Jupyter from the project root directory and open Breast_Cancer_detection_code.ipynb:bash
jupyter notebook Breast_Cancer_detection_code.ipynb
Use code with caution.
5. Run the cells sequentially from top to bottom. Keeping the working directory at the repository root ensures relative paths to data/Original Dataset/ resolve without modification.

Disclaimer

This repository contains image-classification experiments intended strictly for research and educational use. It is not validated for clinical deployment and must not be used for medical diagnosis or treatment decisions.
