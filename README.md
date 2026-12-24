# Medical imaging and machine learning

**Coursework, Biomedical Engineering, University of Girona, 2024–2025**

Python · NumPy · OpenCV · scikit-learn · XGBoost · TensorFlow/Keras · pydicom

From opening a DICOM file for the first time to training a U-Net. The six practical sessions of *Medical Image Analysis for Diagnosis* are here with their code and their complete reports, and there are two more notebooks about diabetes. I prefer to show the real results, also when they are not spectacular.

![Vessels segmented with classic filters and with a U-Net](figures/vessels_classic_vs_unet.png)

*The same three retinas, segmented by our first program and by our U-Net.*

## The six sessions

| | What we did | Result | Code | Report |
|---|---|---|---|---|
| 1 | **DICOM.** What is inside the file, window and level, and a raw mammography processed by hand | Correlation of 0.89 with the image processed by the manufacturer | [notebook](notebooks/6_dicom_processing.ipynb) | [PDF](reports/1_dicom_ca.pdf) |
| 2 | **Retinal vessels.** Sobel, threshold and morphology, and our own Dice function | Mean Dice from 0.49 to 0.55, 20 images | [notebook](notebooks/1_retinal_vessel_segmentation.ipynb) | [PDF](reports/2_retinal_vessels_ca.pdf) |
| 3 | **Mammography.** Probability of each pixel from its position and its intensity | Dice: breast 0.96, background 0.94, pectoral 0.85 | [notebook](notebooks/2_mammography_segmentation.ipynb) | [PDF](reports/3_mammography_ca.pdf) |
| 4 | **Melanoma, classic way.** Colour and texture features, and several classifiers | Accuracy from 0.50 to 0.80, 250 validation images | [notebook](notebooks/3_melanoma_cad.ipynb) | [PDF](reports/4_melanoma_ca.pdf) |
| 5 | **Melanoma, transfer learning.** VGG, ResNet, MobileNet and others, already trained | Accuracy 0.79, but it finds many more melanomas | [notebook](notebooks/7_skin_lesions_transfer_learning.ipynb) | [PDF](reports/5_transfer_learning_ca.pdf) |
| 6 | **Retinal vessels, U-Net.** The problem of session 2 again, with deep learning | Mean IoU from 0.71 to 0.82, 20 images | [notebook](notebooks/8_retinal_vessels_unet.ipynb) | [PDF](reports/6_unet_ca.pdf) |

The reports are in Catalan, and they have all the tests we did, one by one, with the images. They are long because we wanted to understand why each change worked or not.

## Two diagnoses of the same lesion

In session 4 we chose the features ourselves: colour in three colour spaces, histograms, texture. We tried asymmetry, borders and diameter too, because a dermatologist looks at them, and they made it worse. In the end the simple things won, and changing k-NN for XGBoost did the rest.

In session 5 we wanted to pass 0.90 with a network already trained with millions of photographs. **We did not.** But look at the errors:

| 125 melanomas, 125 benign lesions | Accuracy | Melanomas found | False alarms |
|---|---|---|---|
| Session 4, our features + XGBoost | **0.804** | 93 | **17** |
| Session 5, VGG16 fine-tuned | 0.792 | **114** | 41 |

With the accuracy alone, session 4 is better. If I think about the patient, I am not so sure: the first one misses 32 melanomas, and the second one misses 11.

## The U-Net, step by step

| Change | Mean IoU on test | Kept? |
|---|---|---|
| Original network | 0.709 | |
| Data augmentation of session 5 | 0.458 | No |
| Dropout of 30% | 0.716 | Yes |
| More filters in each level | 0.761 | Yes |
| LeakyReLU | 0.710 | No |
| Swish | 0.800 | Yes |
| Threshold of 0.3 instead of 0.5 | 0.810 | Yes |
| Filters of 5×5 and 7×7 | 0.809 and 0.789 | No |
| Third convolution in each block, threshold of 0.4 | **0.820** | Yes |
| RMSprop instead of Adam | 0.809, but better in the typical image (higher median) | Yes |
| Learning rate ten times smaller | 0.726 | No |

The augmentation that helped us in session 5 was a disaster here. In a classification you can rotate the image and the answer is the same. In a segmentation, you have to rotate the answer too, and our generator was only rotating the image.

## Two more notebooks

| Notebook | What it does | Result |
|---|---|---|
| [Diabetes](notebooks/4_diabetes_clustering_and_svm.ipynb) | Cleaning, exploration, four types of clustering and SVM | SVM with balanced classes: recall 0.75 ± 0.10, AUC 0.79 ± 0.05 (5 folds) |
| [Neural network from scratch](notebooks/5_neural_network_from_scratch.ipynb) | Feed-forward and backpropagation written in NumPy | Accuracy 0.73, sensitivity 0.72, specificity 0.74 (5 folds) |

## Some honest notes

- In the U-Net we chose the changes and the threshold looking at the same 20 test images, so 0.82, the best one, is a bit optimistic. With a third group of images it would be a fairer number. Also, this IoU is the mean of two classes, vessel and background, and the background is the easy one.
- In session 5 the validation accuracy moves a lot. In the last training it was 0.856 in epoch 39 and 0.792 in epoch 40. So a small difference between two networks does not mean much.
- In the diabetes notebook, two clustering tests give an accuracy of 1.0 and 0.97. **They are not good results.** After adding columns with the clusters and the outcome, the "all columns except the last" selection included the answer in the data. The numbers to look at are the cross-validated ones of the SVM.
- In the neural network from scratch the data are scaled before splitting the folds, so the result can be a little optimistic. In the final SVM of the diabetes notebook the scaling and SMOTE are done inside each fold, which is the correct way.

## Data

The data sets are not included: they were given by the course and are not ours to share. The paths point to a `data/` folder. The DICOM images that appear in the reports were already anonymised.

## Credits

The six sessions were done with Mireia Ferrer, and the two other notebooks were group work. The structure of the sessions follows the guide of the course. The text inside the notebooks is in Catalan.
