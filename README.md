# Iris Flower Classification (Machine Learning)

### Project Overview
An independent data science project focused on building an end-to-end machine learning classification model using Python. The objective is to automatically classify Iris flowers into three distinct species (**Setosa, Versicolor, and Virginica**) based on four physical features: sepal length, sepal width, petal length, and petal width.

### Project Workflow
1. **Data Loading:** Utilized the standard built-in Iris dataset from the Scikit-Learn (`sklearn`) library.
2. **Exploratory Data Analysis (EDA):** Structured the raw numeric arrays into a clean Pandas DataFrame to check for missing entries and inspect dataset statistics.
3. **Data Splitting:** Preprocessed and segmented the data into an **80% training set** for model learning and a **20% testing set** for objective evaluation.
4. **Model Training:** Implemented and trained a **Logistic Regression** classifier using the training inputs (`X_train`, `y_train`).
5. **Evaluation:** Tested model predictions against the unseen test data (`X_test`) to calculate performance.

### Key Results
* **Model Accuracy:** Achieved a perfect **100.00% accuracy score** on the testing dataset, demonstrating optimal classification performance on linearly separable target classes.

### Tech Stack Used
* **Programming Language:** Python 3
* **Development Environment:** Google Colab / Jupyter Notebooks
* **Core Libraries:** Pandas, NumPy, Scikit-Learn
