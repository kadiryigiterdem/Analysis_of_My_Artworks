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

The dataset consists of 543 unique artworks and their available metadata. The metadata includes artwork identifiers, image paths, creation years, creation months, artwork types, and materials.

The artworks were created between 2018 and 2026 and are categorized into 8 artwork types and 18 materials.

During data preparation, image widths, image heights, and aspect ratios were extracted from the artwork images and added to the cleaned dataset.

During color analysis, the following numerical color features were extracted from each artwork:

- Mean red channel intensity
- Mean green channel intensity
- Mean blue channel intensity
- Brightness
- Saturation
- Color entropy

In addition, up to five dominant colors and their relative proportions were extracted from each artwork using K-means clustering.

The extracted color features and dominant color palettes are stored as separate processed datasets.

During CLIP feature extraction, a normalized 512-dimensional image embedding was extracted from each artwork using the pretrained CLIP ViT-B/32 model.

In addition, the following stylistic similarity scores were calculated for each artwork using image-text cosine similarity:

- Realistic similarity score
- Abstract similarity score
- Minimalist similarity score
- Detailed similarity score
- Geometric similarity score
- Expressive similarity score
- Colorful similarity score
- Monochromatic similarity score

The extracted CLIP image embeddings and stylistic similarity scores are stored as separate processed datasets.

These numerical visual features allow visual similarities, artistic style evolution, statistical relationships, and hidden artwork groups to be investigated.

## Dataset Availability and Privacy

The original dataset consists of 543 unique artworks created by me. Since these artworks are part of my personal artistic collection, the complete image dataset is not publicly distributed.

The original images are stored locally and excluded from the GitHub repository. The repository will provide the source code, selected metadata, extracted numerical features, statistical analyses, and research findings as the project progresses.

Selected artwork examples may be included for illustrative purposes. The published feature datasets allow the downstream analyses to be reproduced without requiring access to the original artwork collection.

## Image Selection

To ensure consistency across the dataset, each artwork is represented by a single image. For three-dimensional artworks, such as sculptures, only the front-facing or most representative photograph is included in the analysis. This approach ensures that each artwork contributes equally to the dataset and simplifies image feature extraction, statistical analysis, and clustering.

A limitation of this approach is that visual characteristics visible only from other perspectives may not be captured in the analysis.

## Methodology

The project utilizes the following methods:

- Data collection, cleaning, and preprocessing
- Exploratory data analysis
- Image dimension and aspect ratio analysis
- Numerical color feature extraction
- Color feature distribution and correlation analysis
- Dominant color palette extraction using K-means clustering
- Collection-level and artwork type color palette analysis
- Image embedding extraction using the pretrained CLIP model
- Stylistic similarity score extraction using image-text cosine similarity
- Temporal color feature analysis
- Temporal stylistic feature analysis
- Temporal visual similarity and within-year visual diversity analysis
- Temporal correlation analysis using Spearman correlation
- Temporal linear regression analysis
- Statistical hypothesis testing
- Dimensionality reduction and unsupervised clustering

## Notebook Overview

| Notebook | Description |
|---|---|
| [01_data_preparation.ipynb](notebooks/01_data_preparation.ipynb) | Dataset preparation, metadata cleaning, image validation, image property extraction, and CLIP model verification. |
| [02_exploratory_data_analysis.ipynb](notebooks/02_exploratory_data_analysis.ipynb) | Descriptive statistics, categorical distributions, temporal distributions, and image property analysis. |
| [03_color_analysis.ipynb](notebooks/03_color_analysis.ipynb) | Numerical color feature extraction, color feature analysis, dominant color palette extraction, and representative color palette analysis. |
| [04_clip_feature_extraction.ipynb](notebooks/04_clip_feature_extraction.ipynb) | CLIP image embedding extraction, stylistic similarity score calculation, feature dataset validation, and feature dataset preparation. |
| [05_artistic_style_evolution.ipynb](notebooks/05_artistic_style_evolution.ipynb) | Temporal color feature analysis, temporal stylistic feature analysis, temporal visual similarity analysis, within-year visual diversity analysis, and temporal correlation and regression analysis. |

## Processed Datasets

| Dataset | Description | Number of Records |
|---|---|---:|
| [artworks_cleaned.csv](data/processed/artworks_cleaned.csv) | Cleaned artwork metadata and extracted image properties. | 543 |
| [color_features.csv](data/processed/color_features.csv) | Mean RGB intensities, brightness, saturation, and color entropy. | 543 |
| [color_palettes.csv](data/processed/color_palettes.csv) | Dominant RGB colors, color ranks, and relative color proportions. | 2614 |
| [clip_embeddings.csv](data/processed/clip_embeddings.csv) | Normalized 512-dimensional CLIP image embeddings. | 543 |
| [clip_style_scores.csv](data/processed/clip_style_scores.csv) | Eight CLIP-based stylistic similarity scores calculated using image-text cosine similarity. | 543 |

The processed datasets can be combined using the unique artwork identifier.

The extracted numerical color features, dominant color palettes, CLIP image embeddings, and stylistic similarity scores allow subsequent analyses to be performed without requiring access to the original artwork images or repeating the feature extraction processes.

## Preliminary Findings

### Exploratory Data Analysis

- The dataset consists of 543 artworks created between 2018 and 2026.
- Pixel artworks constitute the largest artwork type category, accounting for approximately 54.88% of the collection.
- Digital is the most frequently recorded material.
- The highest annual artwork frequency in the collection occurs in 2020, with 159 artworks.
- Approximately 65.56% of the artwork images have a square aspect ratio.

### Color Analysis

- The red channel has the highest mean intensity, followed by the green and blue channels.
- The mean brightness and saturation values are approximately 0.584 and 0.352, respectively.
- Paintings and masks have the highest mean color entropy values, while logos and pixel artworks have the lowest.
- Drawings have the lowest mean saturation among the artwork types.
- Brightness exhibits strong positive correlations with mean RGB channel intensities.
- The collection-level color palette is predominantly composed of neutral and muted colors.
- The five most prominent representative colors account for approximately 77.38% of the collection-level palette.
- Representative color palettes reveal similarities and differences in color characteristics across artwork types.

### Artistic Style Evolution

- The numerical color characteristics exhibit considerable temporal variation without consistently following increasing or decreasing trends.
- The annual mean color entropy decreases considerably between 2019 and 2020, which may be associated with the increased proportion of pixel artworks.
- The annual mean minimalist similarity score reaches its highest value in 2020 (0.2432).
- All eight annual mean stylistic similarity scores are below their corresponding collection-level means in 2026.
- The annual CLIP embedding centroids exhibit relatively high visual similarities between 2020 and 2025.
- The largest consecutive-year visual changes are observed between 2019 and 2020 and between 2025 and 2026, with cosine distances of approximately 0.2130 and 0.1076, respectively.
- The mean within-year visual diversity reaches its lowest value in 2020 (0.2860) and its highest value in 2026 (0.5429).
- The minimalist similarity score exhibits the strongest observed temporal relationship, with a Spearman correlation coefficient of -0.4742 and an estimated annual regression slope of approximately -0.0051.
- The fitted linear temporal relationship explains approximately 21.71% of the observed variation in the minimalist similarity score.
- The negative temporal relationship associated with the minimalist similarity score is also observed within drawings and pixel artworks.
- The temporal relationships observed within individual artwork types do not consistently correspond to the collection-level temporal relationships.
- Changes in artwork type composition may partially explain the observed collection-level temporal patterns.

These findings indicate that the visual and stylistic characteristics of the artwork collection have changed throughout the creation period. The observed changes are characterized by periods of relative visual stability, considerable visual transitions, and changes in within-year visual diversity rather than a single consistent temporal trend.

These findings contribute to answering RQ1 and RQ2. Further analyses will investigate statistical significance and hidden artwork groups.

The current findings are exploratory and do not establish statistical significance or causal relationships.

### Selected Visualizations

#### Artwork Type Distribution

![Artwork Type Distribution](results/figures/eda/artwork_type_distribution.png)

#### Annual Artwork Distribution

![Annual Artwork Distribution](results/figures/eda/annual_artwork_distribution.png)

#### Representative Collection Color Palette

![Representative Collection Color Palette](results/figures/color_analysis/collection_color_palette.png)

#### Annual Standardized Stylistic Features

![Annual Standardized Stylistic Features](results/figures/artistic_style_evolution/annual_standardized_style_heatmap.png)

#### Annual Visual Similarity

![Annual Visual Similarity](results/figures/artistic_style_evolution/annual_visual_similarity_heatmap.png)

#### Annual Visual Diversity

![Annual Visual Diversity](results/figures/artistic_style_evolution/annual_visual_diversity.png)

#### Temporal Feature Correlations

![Temporal Feature Correlations](results/figures/artistic_style_evolution/temporal_feature_correlations.png)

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

- [x] Data collection
- [x] Metadata preparation and cleaning
- [x] Image validation and preprocessing
- [x] Image property extraction
- [x] CLIP model verification
- [x] Exploratory data analysis
- [x] Numerical color feature extraction
- [x] Color feature analysis
- [x] Dominant color palette extraction
- [x] Representative color palette analysis
- [x] CLIP feature extraction for the entire artwork collection
- [x] CLIP-based stylistic similarity score extraction
- [x] Temporal color feature analysis
- [x] Temporal stylistic feature analysis
- [x] Temporal visual similarity analysis
- [x] Within-year visual diversity analysis
- [x] Temporal correlation and regression analysis
- [x] Artistic style evolution analysis
- [ ] Statistical hypothesis testing
- [ ] Dimensionality reduction
- [ ] Artwork clustering
- [ ] Final evaluation and documentation