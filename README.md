# IRIS
## Task 6: K-Nearest Neighbors (KNN) Classification
-----

### Objective

The primary goal of this project is to **understand and implement the KNN algorithm** for classification, focusing on data preparation, model tuning, evaluation, and visualization of decision boundaries.

### Tools and Libraries

  * **Python:** The core programming language.
  * **Scikit-learn (`sklearn`):** Used for the `KNeighborsClassifier`, data splitting, scaling, and evaluation metrics.
  * **Pandas:** Used for data manipulation and presenting the confusion matrix.
  * **Matplotlib:** Used for visualizing the decision boundaries and model performance.
  * **NumPy:** Used for numerical operations.

-----

### Dataset

The implementation utilizes the widely-used **Iris Dataset**, which is conveniently loaded directly from Scikit-learn. This dataset contains 150 samples across three species of Iris, with four features: sepal length, sepal width, petal length, and petal width.

### Implementation Steps

The Python script executes the following steps:

1.  **Data Loading and Splitting:** The Iris dataset is loaded and split into training and testing sets (70/30 split).
2.  **Feature Normalization:** The features are **standardized** using `StandardScaler`. This is a critical step for KNN, which relies on distance metrics.
3.  **K-Value Experimentation:** The model is trained and tested using a range of **different $K$ values** (e.g., 1, 3, 5, 7, 9, 11) to find the optimal number of neighbors that minimizes error.
4.  **Model Training and Prediction:** The `KNeighborsClassifier` is trained with the optimal $K$.
5.  **Evaluation:**
      * **Accuracy Score:** Calculated on the test set.
      * **Confusion Matrix:** Generated to assess the performance of the classifier for each individual class.
6.  **Visualization:** A plot is generated showing the **decision boundary** of the KNN model, using the first two features (Sepal Length and Sepal Width) for a 2D representation.

-----

### Results and Analysis

The analysis section of the script identifies the optimal $K$ value and provides the final performance metrics.

| Metric | Value |
| :--- | :--- |
| **Optimal K** | *(Value determined by the script, e.g., 3, 5, or 7)* |
| **Test Accuracy** | *(Calculated accuracy, e.g., 0.9778)* |

#### Confusion Matrix:

The confusion matrix (e.g., for $K=3$) helps visualize how well each class was predicted:

| Predicted \\ True | Setosa | Versicolor | Virginica |
| :--- | :--- | :--- | :--- |
| **Setosa** | 19 | 0 | 0 |
| **Versicolor** | 0 | 13 | 0 |
| **Virginica** | 0 | 1 | 12 |

-----

  * **Decision Boundary Visualization:** The plot demonstrates the non-linear, piece-wise nature of the KNN decision boundary. It shows how the model separates the three classes in the feature space, with the boundary often becoming more complex with smaller $K$ values.

-----

### How to Run

1.  **Clone the repository:**

    ```bash
    git clone [your-repo-link]
    cd [your-repo-name]
    ```

2.  **Install dependencies:**

    ```bash
    pip install scikit-learn pandas matplotlib numpy
    ```

3.  **Execute the Python script:**

    ```bash
    python knn_classification.py # Assuming you name the file 'knn_classification.py'
    ```
