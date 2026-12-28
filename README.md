# Breast Cancer Detection

Image-classification experiments using a custom convolutional neural network (CNN) and ImageNet-pretrained transfer-learning models. This repository is for research and education; it is not a clinical tool.

## Project contents

- `Breast_Cancer_detection_code.ipynb` — image loading, preprocessing, model training, evaluation, and comparison experiments.
- `requirements.txt` — Python packages used by the notebook.
- `data/` — local dataset location; ignored by Git and not included in this repository.

## Dataset

The notebook can be used with the JPEG release of [CBIS-DDSM: Breast Cancer Image Dataset on Kaggle](https://www.kaggle.com/datasets/awsaf49/cbis-ddsm-breast-cancer-image-dataset?select=jpeg). CBIS-DDSM (Curated Breast Imaging Subset of the Digital Database for Screening Mammography) is a curated mammography collection with pathology-confirmed cases and associated region-of-interest information. The Kaggle page describes its JPEG release as 10,239 images from 1,566 participants, with normal, benign, and malignant cases.

The dataset is not included here. The Kaggle page lists an approximately 6 GB image collection, and use is subject to the source terms: the Kaggle listing identifies CC BY-SA 3.0 and points to The Cancer Imaging Archive (TCIA) Data Usage Policy. Read and follow the current terms and attribution requirements before downloading or redistributing data.

### Download

1. Sign in to Kaggle and download the dataset, or install the Kaggle CLI:

   ```powershell
   python -m pip install kaggle
   ```

2. Configure Kaggle credentials outside this repository. On Windows, Kaggle's `kaggle.json` normally belongs in `%USERPROFILE%\.kaggle\kaggle.json`. Never commit this credential file.
3. Download and extract the dataset under `data/`:

   ```powershell
   kaggle datasets download -d awsaf49/cbis-ddsm-breast-cancer-image-dataset -p data --unzip
   ```

### Prepare the notebook input

The notebook's image loader expects one class per subfolder and labels images from the folder names:

```text
data/
└── Original Dataset/
    ├── Cancer/
    │   └── image files
    └── Non-Cancer/
        └── image files
```

The Kaggle download includes image files and metadata; this notebook does **not** parse the CBIS-DDSM CSV files or automatically map images to labels. Prepare the class folders from the dataset metadata before running it. If using a binary `Cancer`/`Non-Cancer` mapping, document the mapping you chose; benign, malignant, and normal are distinct source categories. The notebook also supports multiple class folders, but it does not decide the clinical grouping for you.

## Algorithms and workflow

### Image preparation

- Reads images from class-named directories with OpenCV.
- Resizes each image to `128 × 128` and scales pixel values to `[0, 1]`.
- Creates an 80/20 train/test split with `random_state=42` and one-hot encodes the labels.
- No image augmentation is implemented in the current notebook.

### Custom CNN

The baseline sequential CNN uses two convolution/max-pooling blocks (32 and 64 filters, `3 × 3` kernels), followed by flattening, a 128-unit ReLU dense layer, 0.5 dropout, and a softmax output layer. It is trained with Adam, categorical cross-entropy, batch size 32, and 10 epochs.

### Transfer learning

The notebook loads ImageNet weights without the original classification head, freezes the pretrained backbone, then adds global average pooling, a 128-unit ReLU dense layer, 0.5 dropout, and a softmax classifier. It includes:

- Individual DenseNet121 and ResNet50 experiments.
- A comparison of ResNet50, DenseNet121, InceptionV3, and EfficientNetB0.
- A broader attempted sweep of ResNet50/101/152; DenseNet121/169/201; InceptionV3 and InceptionResNetV2; EfficientNetB0-B7; MobileNet, MobileNetV2, MobileNetV3Large/Small; VGG16/19; and Xception.

The standalone DenseNet121 run uses 10 epochs and ResNet50 uses 20; the four-model comparison uses 10 epochs per model, and the broader sweep attempts 5 epochs per model. The notebook reports accuracy, loss, and classification reports, and includes confusion-matrix plotting helpers. These are models attempted in code, not a claim that every architecture completed successfully or achieved a particular score.

## Setup and run

Use a Python version supported by the TensorFlow release installed in your environment.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter notebook Breast_Cancer_detection_code.ipynb
```

Run the notebook from the project root so the relative dataset path resolves.

## Evaluation limitations

The notebook passes the same 20% split as `validation_data` during training and then uses it again for final evaluation. It is therefore not an independent test set, and reported metrics should be treated as exploratory rather than unbiased generalization estimates. Use separate training, validation, and held-out test sets (and participant-level splitting) before making performance claims.

## Data citation

Please cite the source dataset and follow its usage terms:

> Rebecca Sawyer Lee, Francisco Gimenez, Assaf Hoogi, and Daniel Rubin (2016). *Curated Breast Imaging Subset of DDSM [Dataset].* The Cancer Imaging Archive. https://doi.org/10.7937/K9/TCIA.2016.7O02S9CY

- [Kaggle dataset page](https://www.kaggle.com/datasets/awsaf49/cbis-ddsm-breast-cancer-image-dataset)
- [TCIA Data Usage Policy](https://wiki.cancerimagingarchive.net/x/c4hF)
- [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)

## Disclaimer

This project is for research and educational use only. It has not been validated for clinical deployment and must not be used to diagnose, screen, or make treatment decisions.
