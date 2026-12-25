# Diabetes prediction, with a neural network from scratch

**Intelligent Management of Medical Data and Knowledge, University of Girona, 2024–2025 · team of 5, with Mireia Ferrer and three more classmates**

Python · NumPy · scikit-learn

*Project 2 of the course. [Project 1](https://github.com/iauladell/microbiome-compositional-data) is the gut microbiome and obesity, in R.*

| | |
|---|---|
| **[Final report](report_ca.pdf)** | 125 pages, in Catalan, with all the tests |
| **[Neural network](2_neural_network_from_scratch.ipynb)** | My code: layers, activation functions, cost, feed-forward and backpropagation, only with NumPy |
| **[Cleaning, clustering and SVM](1_clustering_and_svm.ipynb)** | Exploration of the data, four types of clustering and a support vector machine |
| **[Data](Dataset_grup_1_2.csv)** | The 250 women of our group |

## The problem

With six simple values (pregnancies, glucose, blood pressure, body mass index, family history and age), can we know if a woman has diabetes?

In medicine the two errors are not the same. If the model says "yes" and it is "no", there is one more test. If it says "no" and it is "yes", a person goes home without knowing it. So we looked at the sensitivity before the accuracy.

## The neural network

I did not want to call a library and get a number. Following the guide of the course, I wrote each piece and looked at what it was doing:

1. Random weights and biases for each layer.
2. ReLU in the hidden layer and sigmoid at the end, to have a probability.
3. The cost, and the derivative of everything.
4. Backpropagation and gradient descent.
5. Five folds, to test always with women that the network has not seen.

Then I changed one thing each time: neurons, layers, epochs, learning rate, activation functions and inputs. The final one is small: **6 inputs, 12 neurons and 1 output**, 800 epochs, learning rate 0.005.

## Results (5 folds)

| | Neural network | SVM |
|---|---|---|
| Accuracy | 0.73 | 0.71 ± 0.05 |
| Sensitivity | 0.72 | **0.75 ± 0.10** |
| Specificity | **0.74** | 0.69 ± 0.10 |
| F1 | **0.71** | 0.63 ± 0.05 |

The network is more balanced. The SVM finds a few more women with diabetes. With 250 women, the difference is small.

![ROC curves of the SVM, one for each fold](svm_roc.png)

## What I would correct today

- In the report we say that fuzzy K-means was the best (sensitivity 0.80). I would not say it now. Some clustering tests had the answer inside the data by mistake, and that is why two of them give 1.0 and 0.97. In the tests where the outcome was out, the sensitivity was 0.64.
- In the neural network the data are scaled before dividing the folds, so the result can be a little optimistic. In the SVM it is done inside each fold, which is the correct way.

## Data

It is a part of the [Pima Indians Diabetes Database](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database), a public data set of the National Institute of Diabetes and Digestive and Kidney Diseases (United States).

## Run it

Open the notebooks with the CSV in the same folder. They were written in Google Colab: outside it, skip the cell that uploads the file.
