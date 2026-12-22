# Machine Learning for Space Biology

Nine Python notebooks analyzing open NASA space biology data. Most of them study how spaceflight affects the mouse eye, from loading RNA-seq tables through clustering, predictive modeling, differential expression and explainable AI. The capstone classifies microscopy images of cell nuclei from radiation experiments.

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
| 9 | [Microscopy capstone](notebooks/09_microscopy_capstone.ipynb) | Classifying radiation type, sex and strain from nucleus images with an SVM and a CNN | scikit-learn, TensorFlow |

## Data

All data is public and is downloaded when the notebooks run.

| Source | Contents | Samples used |
|---|---|---|
| [OSD-255](https://osdr.nasa.gov/bio/repo/data/studies/OSD-255) | Retina RNA-seq from the Rodent Research 9 mission | 8 flight, 8 ground control |
| [OSD-583](https://osdr.nasa.gov/bio/repo/data/studies/OSD-583) | Intraocular pressure (tonometry) | 16 matched to OSD-255 |
| [OSD-568](https://osdr.nasa.gov/bio/repo/data/studies/OSD-568) | PECAM immunostaining microscopy | 11 matched to OSD-255 |
| `s3://nasa-bps-training-data` | Fluorescence microscopy of irradiated mouse cell nuclei | Example images in notebook 3; 2,438 images in notebook 9 |
| [OSD-366](https://osdr.nasa.gov/bio/repo/data/studies/OSD-366) | Sex and strain of the mice behind the microscopy images | Matched by plate and well |

## What the notebooks show

- **Flight and ground samples separate on pre-selected genes.** With 353 differentially expressed genes, k-means and a Gaussian mixture model both split all 16 samples by condition. Those genes were chosen using the same labels, so this describes the data and is not independent evidence.
- **The separation is weaker without that selection.** On all 23,419 genes, k-means with two clusters puts 4 of the 16 samples with the other group.
- **Differential expression finds a small set of genes.** Notebook 8 identifies 35 genes at an adjusted p-value below 0.05, after filtering to 7,203 genes.
- **Radiation type can be predicted from nucleus images, but sex can't.** In the capstone, held-out accuracy depended strongly on the label:

| Label | SVM | CNN |
|---|---|---|
| Radiation type (Fe or X-ray) | 85.0% | 81.2% |
| Mouse strain | 70.5% | 47.9% |
| Mouse sex | 52.9% | 52.3% |

![Clustered heatmap of differentially expressed genes](figures/deg_heatmap.png)

## Limitations

- **Notebooks 5, 6 and 7 need a rerun.** An earlier version paired gene expression with eye pressure and PECAM measurements in different mouse orders. The code is fixed, and the affected outputs and answers were cleared until the notebooks are run again.
- **Very small samples in notebooks 5 to 7.** Models that predict eye measurements train on 7 to 12 mice with hundreds to thousands of genes as features and are tested on 3 to 5, so overfitting is expected and test scores are very uncertain.
- **Capstone accuracy may be optimistic.** Images from the same well can appear in both training and test data, and the radiation labels include unirradiated (0 Gy) images. Some of the signal could come from differences between plates instead of DNA damage.
- **Parts of the capstone need a rerun.** The code for the image size histograms, the CNN error plot and Grad-CAM was corrected, and their old outputs were cleared. A new check that tests the SVM on unseen plates and on 0 Gy images hasn't been run yet.
- **Cells without saved output.** Some plots in notebook 2, the Enrichr pathway cells in notebook 8 and the first t-SNE plot in notebook 9 have no saved results.

## Running the notebooks

The notebooks are written for Google Colab, and notebooks 4 to 8 import Colab-only modules. Notebook 9 trains three CNNs, which took about 30 minutes each. Open any notebook in Colab through **File > Open notebook > GitHub** and run the cells from the top. The first cells install the packages it needs.

## Credits

Data: NASA Open Science Data Repository and NASA Biological and Physical Sciences. Course materials: NASA Machine Learning in Space Biology training.
