# codeAlphha_Iris_classification
This project is part of my Data Science internship at CodeAlpha. The goal is to build a machine learning model that can automatically classify Iris flowers into three different species: **Setosa, Versicolor, and Virginica**. The classification is based on four physical features: sepal length, sepal width, petal length, and petal width.
### Project Workflow:
1. **Data Loading:** Used the built-in Iris dataset from the `sklearn` library.
2. **Data Exploration:** Converted the raw data into a structured Pandas DataFrame to check for missing values and view statistical data.
3. **Data Splitting:** Divided the dataset randomly into **80% for training** the model and **20% for testing** its accuracy.
4. **Model Training:** Selected and trained a **Logistic Regression** classifier using the training dataset (`X_train` and `y_train`).
5. **Evaluation:** Tested the model using the remaining unseen test data (`X_test`).

### Final Results:
* **Model Accuracy:** Achieved a perfect **100.00% accuracy score** on the test dataset, meaning the model successfully classified every sample flower correctly.

### Tech Stack Used:
* **Language:** Python
* **Environment:** Google Colab
* **Libraries:** Pandas, NumPy, Scikit-Learn
