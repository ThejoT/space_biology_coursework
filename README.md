# Machine Learning for Space Biology

Eight Python notebooks analyzing open NASA data on how spaceflight affects the mouse eye. They go from loading RNA-seq tables through clustering, predictive modeling, differential expression and explainable AI.

I completed these as guided exercises based on NASA's [Machine Learning in Space Biology training](https://science.nasa.gov/biological-physical/stories/education-opportunities/ai-ml-for-space-biology). The notebook structure and much of the starter code and explanatory text come from the course materials. This is independent coursework and is not endorsed by NASA.

![PCA of retina samples, spaceflight vs ground control](figures/pca_flight_vs_ground.png)

*PCA of 16 mouse retina samples, using 353 genes pre-selected as differentially expressed between the two groups.*

## Notebooks

| # | Notebook | What it covers | Main tools |
|---|---|---|---|
| 1 | [Tabular data](notebooks/01_tabular_data.ipynb) | Loading, filtering, missing values, outliers, scaling | pandas, NumPy |
| 2 | [Data visualization](notebooks/02_data_visualization.ipynb) | Correlation heatmap, histograms, scatter and pair plots | seaborn, Matplotlib |
| 3 | [Image data](notebooks/03_image_data.ipynb) | Microscopy of irradiated cell nuclei: resizing, augmentation, segmentation | Pillow, scikit-image |
| 4 | [Clustering](notebooks/04_clustering.ipynb) | K-means, PCA, Gaussian mixtures, clustered heatmap | scikit-learn, PyDESeq2 |
| 5 | [Regression](notebooks/05_regression.ipynb) | Linear, ridge and Tweedie regression on gene expression | scikit-learn |
| 6 | [Classification](notebooks/06_classification.ipynb) | Random forest, perceptron and logistic regression | scikit-learn |
| 7 | [Explainable AI](notebooks/07_explainable_ai.ipynb) | SHAP values, impurity and permutation importance | SHAP, scikit-learn |
| 8 | [Bioinformatic tools](notebooks/08_bioinformatic_tools.ipynb) | Differential expression and gene set enrichment | PyDESeq2, GSEApy |

## Data

All data is public and is downloaded when the notebooks run.

| Source | Contents | Samples used |
|---|---|---|
| [OSD-255](https://osdr.nasa.gov/bio/repo/data/studies/OSD-255) | Retina RNA-seq from the Rodent Research 9 mission | 8 flight, 8 ground control |
| [OSD-583](https://osdr.nasa.gov/bio/repo/data/studies/OSD-583) | Intraocular pressure (tonometry) | 16 matched to OSD-255 |
| [OSD-568](https://osdr.nasa.gov/bio/repo/data/studies/OSD-568) | PECAM immunostaining microscopy | 11 matched to OSD-255 |
| `s3://nasa-bps-training-data` | Fluorescence microscopy of cell nuclei | Individual example images |

## What the notebooks show

- **Flight and ground samples separate on pre-selected genes.** With 353 differentially expressed genes, k-means and a Gaussian mixture model both split all 16 samples by condition. Those genes were chosen using the same labels, so this describes the data and is not independent evidence.
- **The separation is weaker without that selection.** On all 23,419 genes, k-means with two clusters puts 4 of the 16 samples with the other group.
- **Differential expression finds a small set of genes.** Notebook 8 identifies 35 genes at an adjusted p-value below 0.05, after filtering to 7,203 genes.

![Clustered heatmap of differentially expressed genes](figures/deg_heatmap.png)

## Limitations

- **Sample alignment in notebooks 5, 6 and 7.** In the models that predict eye pressure or PECAM, the expression rows and the measurements are not in the same sample order. Scores and gene rankings from those models should not be interpreted until this is fixed and the notebooks are rerun.
- **Very small samples.** Models train on 7 to 12 mice with hundreds to thousands of genes as features and are tested on 3 to 5, so perfect training scores reflect overfitting.
- **Cells without saved output.** Some plots in notebook 2 and the Enrichr pathway cells in notebook 8 have no saved results.

## Running the notebooks

The notebooks are written for Google Colab, and notebooks 4 to 8 import Colab-only modules. Open one in Colab through **File > Open notebook > GitHub** and run the cells from the top. The first cells install the packages it needs.

## Credits

Data: NASA Open Science Data Repository and NASA Biological and Physical Sciences. Course materials: NASA Machine Learning in Space Biology training.
