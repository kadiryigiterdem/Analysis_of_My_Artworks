# Analysis of My Artworks

## Project Overview
The aim of this project is to analyze the artworks I have created over the years using data science and machine learning techniques. The dataset consists of 543 unique artworks created by me.

The project focuses on understanding the characteristics of my artwork collection, investigating the evolution of my artistic style, analyzing my color preferences, and discovering hidden patterns and groups within my artworks.

## Research Questions
- RQ1: What are the characteristics of my artwork collection?
- RQ2: How has my artistic style evolved over time?
- RQ3: Are changes in my artistic preferences statistically significant?
- RQ4: Can machine learning discover hidden groups in my artworks?

## Motivation
The motivation behind this project is to explore my artistic development from a quantitative perspective. By applying data science techniques to my own artworks, I aim to identify patterns, changes, and similarities that may not be immediately apparent through subjective observation.

## Dataset
The dataset consists of 543 unique artworks and their available metadata. The metadata includes artwork identifiers, image paths, creation years, creation months, artwork types, and materials where reliable information is available.

Additional features will be extracted directly from the artwork images during the analysis.

During data preparation, image widths, image heights, and aspect ratios are extracted from the artwork images and added to the cleaned dataset.

## Dataset Availability and Privacy
The original dataset consists of 543 unique artworks created by me. Since these artworks are part of my personal artistic collection, the complete image dataset is not publicly distributed.

The original images are stored locally and excluded from the GitHub repository. The repository will provide the source code, selected metadata, extracted numerical features, statistical analyses, and research findings as the project progresses.

Selected artwork examples may be included for illustrative purposes. The published feature datasets allow the downstream analyses to be reproduced without requiring access to the original artwork collection.

## Image Selection
To ensure consistency across the dataset, each artwork is represented by a single image. For three-dimensional artworks, such as sculptures, only the front-facing or most representative photograph is included in the analysis. This approach ensures that each artwork contributes equally to the dataset and simplifies image feature extraction, statistical analysis, and clustering.

A limitation of this approach is that visual characteristics visible only from other perspectives may not be captured in the analysis.

## Methodology
The project will utilize the following methods:

- Data collection, cleaning, and preprocessing
- Exploratory data analysis
- Color palette and image feature extraction
- Feature extraction using the pretrained CLIP model
- Analysis of artistic style evolution over time
- Statistical hypothesis testing
- Dimensionality reduction and unsupervised clustering

## Technologies
- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- scikit-learn
- Pillow
- PyTorch
- CLIP
- Jupyter Notebook

## Environment Setup
The project is developed using Python 3.11.9.

Create and activate a virtual environment on Windows:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install the required dependencies:

```powershell
python -m pip install -r requirements.txt --extra-index-url https://download.pytorch.org/whl/cpu
```

The project uses PyTorch 2.6.0 and torchvision 0.21.0 with CPU support to ensure compatibility with OpenAI CLIP.

The pretrained CLIP ViT-B/32 model is downloaded automatically when it is loaded for the first time.

The original artwork images are required to execute the image preprocessing and feature extraction stages. Subsequent analyses will use the processed numerical datasets.

## Project Status
The project is currently under development as part of the DSA 210 course at Sabancı University.