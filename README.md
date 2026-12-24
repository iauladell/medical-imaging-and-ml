# Medical imaging and machine learning notebooks

**Coursework, Biomedical Engineering, University of Girona**

Python · NumPy · OpenCV · scikit-learn · XGBoost · LightGBM

Five notebooks, from the simplest filter to a neural network without any library. I prefer to show the real results, also when they are not spectacular.

| Notebook | What it does | Result |
|---|---|---|
| [1. Retinal vessels](notebooks/1_retinal_vessel_segmentation.ipynb) | Sobel, threshold and morphology, measured with our own Dice function | Mean Dice from 0.49 to 0.55 on 20 images |
| [2. Mammography](notebooks/2_mammography_segmentation.ipynb) | Probability of each pixel from its position and its intensity | Mean Dice: breast 0.96, background 0.94, pectoral 0.85 |
| [3. Melanoma](notebooks/3_melanoma_cad.ipynb) | Image features and classical classifiers, melanoma against benign keratosis | Accuracy 0.80 on 250 validation images |
| [4. Diabetes](notebooks/4_diabetes_clustering_and_svm.ipynb) | Cleaning, exploration, four types of clustering and SVM | SVM with balanced classes: recall 0.75 ± 0.10, AUC 0.79 ± 0.05 (5 folds) |
| [5. Neural network from scratch](notebooks/5_neural_network_from_scratch.ipynb) | Feed-forward and backpropagation written in NumPy | Accuracy 0.73, sensitivity 0.72, specificity 0.74 (5 folds) |

![Improvement of the vessel segmentation](figures/vessels_dice_improvement.png)

## Some honest notes

- In notebook 4, two clustering tests give an accuracy of 1.0 and 0.97. **They are not good results.** After adding columns with the clusters and the outcome, the "all columns except the last" selection included the answer in the data. The numbers to look at are the cross-validated ones of the SVM.
- In notebook 5 the data are scaled before splitting the folds, so the result can be a little optimistic. In the final SVM of notebook 4 the scaling and SMOTE are done inside each fold, which is the correct way.
- In medicine, missing a patient is worse than a false alarm. This is why I look at sensitivity and not only at accuracy.

## Data

The data sets are not included: they were given by the course and are not ours to share. The paths point to a `data/` folder.

## Credits

Notebooks 1 to 3 were done with Mireia Ferrer, and notebooks 4 and 5 were group work. The structure of 1 to 3 follows the guide of the course. The text inside the notebooks is in Catalan.
