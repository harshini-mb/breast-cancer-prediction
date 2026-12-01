Breast Cancer Detection
Live application: https://breast-cancer-predictionn.vercel.app/

Project overview
Breast Cancer Detection is an educational machine-learning web application that estimates whether a breast tumour measurement pattern is classified as benign or malignant. The live page describes the project as using six measurements and provides sample benign, malignant, and reset-to-average controls.

Important: This is a learning demonstration, not a medical device or diagnostic service. Its output must not be used to diagnose cancer, rule out cancer, or make treatment decisions. Anyone with a health concern should consult a qualified healthcare professional.

Dataset
This project presentation package includes breast_cancer_wisconsin_diagnostic.csv, a CSV version of the Wisconsin Diagnostic Breast Cancer dataset distributed with scikit-learn.
- Rows: 569 samples
- Predictor columns: 30 numeric measurements
- Target column: diagnosis
- Classes: 357 benign and 212 malignant
  
- Feature families: radius, texture, perimeter, area, smoothness, compactness, concavity, concave points, symmetry, and fractal dimension; each is represented by mean, standard error, and worst values.
The live website describes six user-entered measurements. The CSV contains the complete 30-feature dataset; use only the exact six features expected by the application's code when reproducing its prediction pipeline. Do not assume the six inputs or their order without checking the source code.

Project workflow (high-level)
1. Obtain labelled tumour-measurement records.
2. Inspect and prepare the numeric features and diagnosis labels.
3. Train a supervised classification model using the project's chosen algorithm.
4. Evaluate the model on data not used for training.
5. Connect the trained model to the website's six-input form.
6. Display the predicted class with a clear educational-use warning.
Model and metrics: Enter the exact algorithm, train/test split, preprocessing, and measured evaluation results from your implementation. Do not copy accuracy figures from another project or dataset run.
Dataset source and attribution
Wisconsin Diagnostic Breast Cancer dataset, UCI Machine Learning Repository, dataset 17.


Wolberg, W., Mangasarian, O., Street, N., & Street, W. (1993). Breast Cancer Wisconsin (Diagnostic). UCI Machine Learning Repository. https://doi.org/10.24432/C5DW2B

License: CC BY 4.0. Credit the UCI repository and original dataset authors when reusing or redistributing the dataset.
Files
- breast_cancer_wisconsin_diagnostic.csv — dataset (569 rows, 31 columns including diagnosis)
- README.md — project and dataset documentation
  
Tech stack
Document the technologies actually used in your deployed implementation (for example, Python, scikit-learn, Flask/FastAPI, HTML/CSS/JavaScript, and Vercel). Confirm these from the repository rather than listing technologies that are not present.
