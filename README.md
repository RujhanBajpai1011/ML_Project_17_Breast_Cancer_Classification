# 🎗️ Breast Cancer Classification

This project implements a Logistic Regression model to classify breast cancer as either Malignant (0) or Benign (1). It leverages the well-known Breast Cancer Wisconsin (Diagnostic) dataset available through scikit-learn, demonstrating a complete machine learning workflow from data loading and exploration to model training and prediction.

## 📊 Dataset

The dataset used in this project is the Breast Cancer Wisconsin (Diagnostic) dataset, loaded directly from `sklearn.datasets.load_breast_cancer()`. This dataset contains features computed from a digitized image of a fine needle aspirate (FNA) of a breast mass.

Key features include 30 numerical attributes representing characteristics of cell nuclei, such as:

• **mean radius**
• **mean texture**
• **mean perimeter**
• **mean area**
• **mean smoothness**
• **mean compactness**
• **mean concavity**
• **mean concave points**
• **mean symmetry**
• **mean fractal dimension**

For each of these features, mean, standard error, and "worst" (largest) values are provided, resulting in 30 features.

The target variable (label) indicates the diagnosis:

• **0**: Malignant (cancerous)
• **1**: Benign (non-cancerous)

The dataset comprises 569 instances with 30 features and the label column.

## ✨ Features

**Data Loading and Initial Exploration**: Loads the Breast Cancer dataset from sklearn.datasets and converts it into a pandas DataFrame. It displays the first and last five rows, checks the dataset's shape, and provides an info() summary to understand data types and non-null counts.

**Target Variable Integration**: Adds the target column (diagnosis) to the DataFrame, renaming it to label for clarity.

**Missing Value Check**: Verifies that there are no missing values in the dataset, ensuring data quality.

**Statistical Summary**: Provides descriptive statistics for all numerical features, offering insights into their distribution and range.

**Target Distribution Analysis**: Analyzes the distribution of the label column to understand the balance between malignant and benign cases. It also shows the mean of features for both malignant and benign groups, highlighting potential differences.

**Data Separation**: Divides the dataset into features (X, all columns except label) and the target variable (Y, the label column).

**Data Splitting**: Splits the data into training and testing sets (80% training, 20% testing) using a random_state for reproducibility.

**Logistic Regression Model Training**: Initializes and trains a Logistic Regression classifier using the training data. A ConvergenceWarning might appear, suggesting data scaling for better convergence, but the model still fits.

**Model Evaluation**: Calculates and prints the accuracy score of the trained model on both the training and unseen test datasets.

**Predictive System**: Includes a practical example demonstrating how to use the trained model to predict the cancer classification (Malignant or Benign) for a new set of input data (30 features).

## 🛠️ Technologies Used

• **Python**: The primary programming language.
• **pandas**: For efficient data manipulation and structuring.
• **numpy**: For numerical operations, especially when reshaping data for single predictions.
• **scikit-learn**: For core machine learning functionalities, including:
  • **sklearn.datasets.load_breast_cancer**: To load the dataset.
  • **train_test_split**: For dividing the dataset into training and testing sets.
  • **LogisticRegression**: The classification algorithm used.
  • **accuracy_score**: For evaluating model performance.

## 📦 Requirements

To run this project, you will need the following Python libraries installed:

• pandas
• numpy
• scikit-learn

## 🚀 Getting Started

Follow these steps to set up and run the Breast Cancer Classification project on your local machine:

### **Installation**

1. Clone the repository (if applicable):
```bash
git clone <repository_url>
cd <repository_name>
```

2. Install the required Python packages:
```bash
pip install pandas numpy scikit-learn
```

### **Usage**

1. **Run the Jupyter Notebook**: Open and execute all the cells in the `Breast_Cancer_Classification.ipynb` notebook using a Jupyter environment (e.g., Jupyter Lab, Jupyter Notebook, Google Colab).

The notebook will:
• Load and preprocess the breast cancer dataset.
• Perform initial data analysis.
• Train the Logistic Regression model.
• Output the model's accuracy on training and test data.
• Demonstrate a prediction for a sample input, classifying the cancer.

## 📈 Results

The notebook outputs the accuracy scores for the Logistic Regression model on both the training and test datasets.

• **Accuracy on Training Data**: Approximately 0.9473 (94.73%)
• **Accuracy on Test Data**: Approximately 0.9298 (92.98%)

These high accuracy scores indicate that the Logistic Regression model performs very well in classifying breast cancer as malignant or benign based on the provided features and generalizes effectively to unseen data.

## 🧑‍💻 Contributing

Contributions, issues, and feature requests are welcome! Feel free to fork the repository and submit pull requests. You could explore other classification algorithms or advanced preprocessing techniques.

## 📄 License

This project is open-source.
