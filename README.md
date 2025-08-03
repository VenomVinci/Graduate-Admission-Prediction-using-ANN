# Graduate Admission Prediction Using Artificial Neural Networks (ANN)

## Project Overview

This project aims to predict the probability of admission for graduate applicants using an Artificial Neural Network (ANN). By leveraging key applicant metrics such as GRE scores, TOEFL scores, university rating, statement of purpose strength, letters of recommendation, undergraduate GPA, and research experience, the model estimates the likelihood of admission into a graduate program.

The dataset used is sourced from Kaggle and contains real-world admission data, making this project a practical example of applying deep learning techniques to predictive modeling in education.

---

## Dataset

* **Source:** [Kaggle - Graduate Admission Dataset](https://www.kaggle.com/datasets/mohansacharya/graduate-admissions)
* **Features:**

  * GRE Score (out of 340)
  * TOEFL Score (out of 120)
  * University Rating (1 to 5)
  * Statement of Purpose (SOP) strength (1 to 5)
  * Letter of Recommendation (LOR) strength (1 to 5)
  * Undergraduate GPA (out of 10)
  * Research Experience (binary: 0 or 1)
* **Target:**

  * Chance of Admit (a float value between 0 and 1 indicating probability of admission)

---

## Model Architecture

* **Input Layer:** Accepts normalized feature vectors representing each applicant.
* **Hidden Layers:** Two fully connected (Dense) layers with ReLU activation to capture nonlinear relationships between features.
* **Output Layer:** Single neuron with a sigmoid activation function to output a probability between 0 and 1.
* **Loss Function:** Mean Squared Error (MSE), suitable for regression tasks.
* **Optimizer:** Adam optimizer for efficient training.

---

## Methodology

1. **Data Preprocessing:**

   * Features normalized using Min-Max scaling for stable and faster convergence.
   * Dataset split into training and testing sets to validate model performance.

2. **Model Training:**

   * The ANN is trained over multiple epochs with batch gradient descent.
   * Loss and performance metrics tracked to monitor learning progress.

3. **Evaluation:**

   * Model performance evaluated using metrics like R² Score, MAE (Mean Absolute Error), MSE (Mean Squared Error), and RMSE (Root Mean Squared Error).
   * Visualizations such as loss curves help in diagnosing underfitting or overfitting.

---

## Results

The model achieved an R² score around 0.80, indicating that it explains approximately 80% of the variance in admission chances. The error metrics confirm the model’s ability to generalize well to unseen data, making it a useful tool for preliminary admission likelihood assessment.

---

## Usage

1. Clone the repository or copy the notebook.
2. Ensure all dependencies are installed (`tensorflow`, `pandas`, `numpy`, `scikit-learn`, `matplotlib`).
3. Run the notebook to:

   * Load and preprocess data.
   * Train the ANN model.
   * Evaluate performance.
   * Predict admission chances for new applicants.

---

## Future Enhancements

* Experiment with deeper or more complex architectures (e.g., dropout layers, batch normalization).
* Use additional data features such as applicant demographics or program-specific factors.
* Explore other regression models (Random Forests, Gradient Boosting) for comparative analysis.
* Develop a web interface or API for real-time admission prediction.

---

