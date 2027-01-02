# Analysis of My Artworks

[View the Final Project Presentation](presentation/README.md)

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

During artwork clustering analysis, Principal Component Analysis was applied to reduce the dimensionality of the normalized CLIP image embeddings while retaining at least 90% of the original embedding variance.

K-means clustering was subsequently applied to the reduced embedding representations to identify groups of artworks exhibiting similar numerical visual and semantic characteristics.

The generated cluster assignments, two-dimensional principal component coordinates, individual silhouette coefficients, and centroid distances are stored as a separate processed dataset.

These numerical visual features allow visual similarities, artistic style evolution, statistical relationships, and hidden artwork groups to be investigated.

## Dataset Availability and Privacy

The original dataset consists of 543 unique artworks created by me. Since these artworks are part of my personal artistic collection, the complete image dataset is not publicly distributed.

The original images are stored locally and excluded from the GitHub repository.

The repository provides the source code, artwork metadata, extracted numerical features, statistical analyses, generated visualizations, analytical result tables, and research findings.

Selected artwork examples are included for illustrative purposes.

The published processed datasets allow the downstream analyses to be reproduced without requiring access to the original artwork collection.

However, the original image preprocessing and feature extraction procedures cannot be fully reproduced without access to the original artwork images.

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
- Statistical hypothesis testing using permutation testing
- Statistical hypothesis testing using Welch's independent two-sample t-test
- Categorical association analysis using the chi-square test of independence
- Statistical effect size calculation using Cohen's d and Cramér's V
- Multiple hypothesis testing correction using the Holm method
- Dimensionality reduction using Principal Component Analysis
- Cluster number evaluation using the elbow method and silhouette scores
- Unsupervised artwork clustering using K-means
- Individual silhouette coefficient analysis
- Clustering stability and categorical agreement analysis using the Adjusted Rand Index
- Categorical, temporal, and numerical visual analysis of discovered artwork clusters
- Standardized cluster feature analysis
- Representative artwork identification using cluster centroid distances
- Integrated research question evaluation and analytical result interpretation

## Notebook Overview

| Notebook | Description |
|---|---|
| [01_data_preparation.ipynb](notebooks/01_data_preparation.ipynb) | Dataset preparation, metadata cleaning, image validation, image property extraction, and CLIP model verification. |
| [02_exploratory_data_analysis.ipynb](notebooks/02_exploratory_data_analysis.ipynb) | Descriptive statistics, categorical distributions, temporal distributions, and image property analysis. |
| [03_color_analysis.ipynb](notebooks/03_color_analysis.ipynb) | Numerical color feature extraction, color feature analysis, dominant color palette extraction, and representative color palette analysis. |
| [04_clip_feature_extraction.ipynb](notebooks/04_clip_feature_extraction.ipynb) | CLIP image embedding extraction, stylistic similarity score calculation, feature dataset validation, and feature dataset preparation. |
| [05_artistic_style_evolution.ipynb](notebooks/05_artistic_style_evolution.ipynb) | Temporal color feature analysis, temporal stylistic feature analysis, temporal visual similarity analysis, within-year visual diversity analysis, and temporal correlation and regression analysis. |
| [06_statistical_hypothesis_testing.ipynb](notebooks/06_statistical_hypothesis_testing.ipynb) | Statistical hypothesis formulation, permutation testing, Welch's t-test, chi-square testing, effect size calculation, and multiple hypothesis testing correction. |
| [07_artwork_clustering.ipynb](notebooks/07_artwork_clustering.ipynb) | Principal Component Analysis, cluster number evaluation, K-means clustering, silhouette analysis, clustering stability examination, cluster characteristic analysis, and representative artwork identification. |
| [08_final_evaluation.ipynb](notebooks/08_final_evaluation.ipynb) | Analytical dataset validation, integrated research question evaluation, combined findings, limitations, future work, and overall project conclusion. |

## Processed Datasets

| Dataset | Description | Number of Records |
|---|---|---:|
| [artworks_cleaned.csv](data/processed/artworks_cleaned.csv) | Cleaned artwork metadata and extracted image properties. | 543 |
| [color_features.csv](data/processed/color_features.csv) | Mean RGB intensities, brightness, saturation, and color entropy. | 543 |
| [color_palettes.csv](data/processed/color_palettes.csv) | Dominant RGB colors, color ranks, and relative color proportions. | 2614 |
| [clip_embeddings.csv](data/processed/clip_embeddings.csv) | Normalized 512-dimensional CLIP image embeddings. | 543 |
| [clip_style_scores.csv](data/processed/clip_style_scores.csv) | Eight CLIP-based stylistic similarity scores calculated using image-text cosine similarity. | 543 |
| [artwork_clusters.csv](data/processed/artwork_clusters.csv) | Generated cluster assignments, two-dimensional principal component coordinates, individual silhouette coefficients, and centroid distances. | 543 |

The processed datasets can be combined using the unique artwork identifier.

The extracted numerical color features, dominant color palettes, CLIP image embeddings, and stylistic similarity scores allow subsequent analyses to be performed without requiring access to the original artwork images or repeating the feature extraction processes.

The generated artwork cluster assignments allow the discovered artwork groups to be examined without repeating dimensionality reduction and clustering.

The statistical hypothesis testing results and supporting statistical tables are stored in the [statistical hypothesis testing results directory](results/tables/statistical_hypothesis_testing/).

The dimensionality reduction results, clustering evaluation metrics, cluster characteristics, and representative artwork identifiers are stored in the [artwork clustering results directory](results/tables/artwork_clustering/).

## Research Findings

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

### Statistical Hypothesis Testing

- The artwork collection is divided into an early creation period consisting of 374 artworks created between 2018 and 2022 and a recent creation period consisting of 169 artworks created between 2023 and 2026.
- The mean abstract similarity score decreases from approximately 0.2253 during the early creation period to 0.2136 during the recent creation period.
- The permutation test indicates a statistically significant difference in mean abstract similarity scores, with a Holm-adjusted p-value of approximately 0.0004.
- The standardized effect size associated with the difference in mean abstract similarity scores, measured using Cohen's d, is approximately -0.6628.
- The mean saturation decreases from approximately 0.3746 during the early creation period to 0.3008 during the recent creation period.
- Welch's t-test indicates a statistically significant difference in mean saturation values, with a Holm-adjusted p-value of approximately 0.0024.
- The standardized effect size associated with the difference in mean saturation values, measured using Cohen's d, is approximately -0.2705.
- The proportion of pixel artworks decreases from approximately 69.25% during the early creation period to 23.08% during the recent creation period.
- The chi-square test indicates a statistically significant association between the aggregated artwork type categories and creation periods.
- Cramér's V is approximately 0.5503, indicating a substantial association between the aggregated artwork type categories and creation periods.
- All three investigated null hypotheses are rejected after applying Holm correction at the significance level of 0.05.

These findings provide exploratory statistical evidence that the selected visual characteristics and artwork type composition differ across creation periods.

However, the observed differences may partially reflect changes in artwork type composition, materials, and image representation rather than exclusively changes in artistic preferences.

### Artwork Clustering

- Principal Component Analysis reduces the dimensionality of the original CLIP image embeddings from 512 to 123 components while retaining approximately 90.09% of the original embedding variance.
- The clustering configuration containing two clusters produces the highest mean silhouette score among the investigated configurations, although the configuration containing three clusters produces a very similar score.
- The discovered clusters contain 231 and 312 artworks, corresponding to approximately 42.54% and 57.46% of the artwork collection, respectively.
- Cluster 0 is predominantly composed of drawings and also contains a considerable proportion of posters and digital artworks, whereas Cluster 1 is predominantly composed of pixel artworks.
- Drawings account for approximately 51.08% of Cluster 0, whereas pixel artworks account for approximately 90.71% of Cluster 1.
- The clustering configuration assigns 283 of the 298 pixel artworks and 118 of the 123 drawings to their respective dominant clusters without directly utilizing the recorded artwork type labels.
- Cluster 0 exhibits a more diverse material composition, whereas approximately 98.08% of the artworks assigned to Cluster 1 are created using digital materials.
- The pixel-art-dominated cluster is particularly prominent during 2020 and 2021, followed by a consistent decrease in its relative representation throughout the subsequent creation years.
- The pixel-art-dominated cluster exhibits higher mean saturation, lower mean color entropy, and higher mean abstract, minimalist, and colorful similarity scores.
- The Adjusted Rand Index between the generated cluster assignments and the recorded artwork types is approximately 0.5631.
- The identified representative artworks are consistent with the dominant artwork types and material compositions of the corresponding clusters.
- The clustering stability examination produces an Adjusted Rand Index of 1.0 across all four investigated alternative random seeds, indicating identical cluster assignments up to cluster label permutation.
- The relatively low overall mean silhouette score of approximately 0.1195 indicates limited separation between the discovered artwork groups.
- A total of 72 artworks, corresponding to approximately 13.26% of the artwork collection, exhibit negative silhouette coefficients.

These findings indicate that unsupervised machine learning can identify meaningful broad patterns within the artwork collection without directly utilizing the recorded artwork type or material labels.

The categorical, temporal, and numerical visual characteristics of the discovered groups are consistent with several findings obtained during the previous exploratory data analysis, color analysis, and artistic style evolution analysis.

However, the discovered groups partially reflect the existing artwork type and material compositions and exhibit considerable overlap in the reduced embedding space.

Consequently, the discovered artwork groups are interpreted as exploratory representations of visual and semantic similarities within the artwork collection rather than definitive artistic style classifications.

The combined findings contribute to answering all four research questions by providing descriptive, temporal, statistical, and unsupervised machine learning perspectives on the artwork collection.

The exploratory data analysis and color analysis characterize the categorical, temporal, and numerical visual properties of the collection, whereas the artistic style evolution analysis identifies temporal patterns and changes in visual and stylistic characteristics.

The statistical hypothesis testing results provide exploratory evidence of differences in selected visual characteristics and artwork type composition across creation periods.

The artwork clustering results reveal broad patterns of visual and semantic similarity within the collection without directly utilizing the recorded artwork type or material labels.

The findings remain specific to the analyzed artwork collection and do not establish causal relationships or universal artistic classifications.

### Research Question Summary

| Research Question | Main Finding |
|---|---|
| RQ1: What are the characteristics of my artwork collection? | The collection exhibits considerable categorical, temporal, dimensional, and numerical color variation, with a predominance of pixel artworks and digital materials. |
| RQ2: How has my artistic style evolved over time? | The visual and stylistic characteristics exhibit periods of relative visual stability, considerable transitions, and changes in within-year visual diversity. |
| RQ3: Are changes in my artistic preferences statistically significant? | All three investigated null hypotheses are rejected after Holm correction, providing exploratory evidence of differences in selected visual characteristics and artwork type composition across creation periods. |
| RQ4: Can machine learning discover hidden groups in my artworks? | Two broad artwork groups are identified through unsupervised machine learning, although the discovered groups exhibit considerable overlap. |

A detailed evaluation of the research questions and the relationships between the analytical findings is provided in the [final evaluation notebook](notebooks/08_final_evaluation.ipynb).

## Selected Visualizations

### Artwork Type Distribution

![Artwork Type Distribution](results/figures/eda/artwork_type_distribution.png)

### Annual Artwork Distribution

![Annual Artwork Distribution](results/figures/eda/annual_artwork_distribution.png)

### Representative Collection Color Palette

![Representative Collection Color Palette](results/figures/color_analysis/collection_color_palette.png)

### Annual Standardized Stylistic Features

![Annual Standardized Stylistic Features](results/figures/artistic_style_evolution/annual_standardized_style_heatmap.png)

### Annual Visual Similarity

![Annual Visual Similarity](results/figures/artistic_style_evolution/annual_visual_similarity_heatmap.png)

### Annual Visual Diversity

![Annual Visual Diversity](results/figures/artistic_style_evolution/annual_visual_diversity.png)

### Temporal Feature Correlations

![Temporal Feature Correlations](results/figures/artistic_style_evolution/temporal_feature_correlations.png)

### Statistical Hypothesis Testing Results

![Holm-Adjusted Hypothesis Test P-Values](results/figures/statistical_hypothesis_testing/adjusted_hypothesis_test_p_values.png)

### Artwork Type Composition by Creation Period

![Artwork Type Composition by Creation Period](results/figures/statistical_hypothesis_testing/artwork_type_composition_by_period.png)

### Artwork Clusters in PCA Space

![Artwork Clusters in PCA Space](results/figures/artwork_clustering/artwork_clusters_pca.png)

### Artwork Type Composition by Cluster

![Artwork Type Composition by Cluster](results/figures/artwork_clustering/cluster_artwork_type_composition.png)

## Limitations

The dataset consists exclusively of artworks created by a single individual. Consequently, the findings are specific to the analyzed artwork collection.

The artwork type, material, and creation year distributions are imbalanced, which may influence collection-level statistics and temporal relationships.

Each artwork is represented by a single image. Numerical visual features may therefore be influenced by image acquisition conditions and may not capture all characteristics of individual artworks.

The CLIP image embeddings and stylistic similarity scores depend on the characteristics of the pretrained model and the selected textual descriptions.

The statistical hypothesis testing results provide exploratory evidence of selected differences across creation periods but do not establish causal relationships.

The relatively low silhouette scores indicate considerable overlap between the discovered artwork groups.

The original artwork images are not publicly distributed, limiting the reproducibility of the original image preprocessing and feature extraction stages.

A more detailed discussion of the methodological limitations is provided in the individual analytical notebooks and the final evaluation notebook.

## Future Work

Potential extensions of the project include:

- Expanding the artwork collection with artworks created during subsequent years.
- Incorporating additional metadata associated with artistic techniques and artwork subjects.
- Utilizing multiple images to represent three-dimensional artworks.
- Investigating alternative pretrained image representation models.
- Examining temporal relationships while accounting for artwork type and material composition.
- Evaluating alternative dimensionality reduction and clustering algorithms.
- Investigating relationships between subjective artistic evaluations and numerical visual representations.

## Conclusion

This project investigated the characteristics, temporal evolution, statistical relationships, and hidden visual patterns of a personal artwork collection consisting of 543 unique artworks created between 2018 and 2026.

Exploratory data analysis and color analysis identified the dominant characteristics of the artwork collection.

Temporal visual analysis revealed periods of relative visual stability, considerable visual transitions, and changes in within-year visual diversity.

Statistical hypothesis testing provided exploratory evidence of statistically significant differences in selected visual characteristics and artwork type composition across creation periods.

Unsupervised machine learning identified two broad artwork groups exhibiting meaningful differences in categorical, temporal, and numerical visual characteristics.

The combined findings address all four research questions and demonstrate how data science and machine learning techniques can provide complementary quantitative perspectives on personal artistic development.

The results remain specific to the analyzed artwork collection and should be interpreted in the context of the identified methodological limitations.

Overall, the project provides a quantitative exploration of my artistic development and identifies patterns, relationships, and similarities that may not be immediately apparent through subjective observation.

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

The original artwork images are required to execute the image preprocessing and feature extraction stages. Subsequent analyses utilize the processed numerical datasets.

## Reproducibility

The project is organized into eight Jupyter notebooks representing the successive analytical stages.

The original artwork images are required to reproduce the original image preprocessing and image-based feature extraction procedures.

However, the processed datasets included in the repository allow the downstream analyses to be performed without access to the original artwork images.

### Execution Using the Published Datasets

After creating the Python environment and installing the required dependencies, the following notebooks can be executed using the published processed datasets:

1. `02_exploratory_data_analysis.ipynb`
2. `05_artistic_style_evolution.ipynb`
3. `06_statistical_hypothesis_testing.ipynb`
4. `07_artwork_clustering.ipynb`
5. `08_final_evaluation.ipynb`

The numerical color features and dominant color palettes generated during color analysis are provided in the processed datasets.

The CLIP image embeddings and stylistic similarity scores are also provided, eliminating the need to repeat the CLIP feature extraction process.

### Execution Using the Original Artwork Images

If the original artwork images are available, they should be placed in the following directory:

`data/raw/images/`

The eight notebooks can then be executed in their numerical order.

The artwork image filenames and metadata records must correspond to the same artwork identifiers.

The original artwork images are excluded from the public repository to preserve the privacy of the personal artwork collection.

### Reproducibility Limitations

The project was developed using Python 3.11.9 in a Windows environment.

The requirements file specifies the package versions associated with the development environment.

Random states are specified for the implemented stochastic analytical procedures where applicable.

However, minor numerical differences may occur across different software versions, operating systems, and hardware configurations.

## Final Presentation

The final presentation summarizes the aim, motivation, research questions, dataset characteristics, implemented methodologies, analytical findings, limitations, and conclusions of the project.

The presentation consists of fifteen slides and can be examined directly through the following link without downloading any files.

[View the Final Project Presentation](presentation/README.md)

## Project Status

The project has been completed as part of the DSA 210 course at Sabancı University.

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
- [x] Statistical hypothesis formulation
- [x] Abstract similarity permutation testing
- [x] Saturation hypothesis testing
- [x] Artwork type composition hypothesis testing
- [x] Statistical effect size calculation
- [x] Multiple hypothesis testing correction
- [x] Statistical hypothesis testing
- [x] Dimensionality reduction using Principal Component Analysis
- [x] Cluster number evaluation
- [x] K-means artwork clustering
- [x] Individual silhouette coefficient analysis
- [x] Clustering stability examination
- [x] Cluster characteristic analysis
- [x] Standardized cluster feature analysis
- [x] Representative artwork identification
- [x] Clustering result export and validation
- [x] Artwork clustering analysis
- [x] Analytical dataset validation
- [x] Integrated research question evaluation
- [x] Combined analytical findings
- [x] Overall limitations and future work
- [x] Final evaluation and conclusion
- [x] Final project documentation
- [x] Reproducibility documentation and verification
- [x] Artwork privacy verification
- [x] Final project presentation
- [x] Directly viewable presentation integration
- [x] Final repository review