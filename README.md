## 📌 Project Overview
This project leverages Deep Neural Networks (DNN) to analyze and classify sales transactions from the US Superstore Dataset. The goal is to predict specific market categories or transaction outcomes based on 13 key features, including shipping modes, regional data, and order dates.

🛠️ Tech Stack
Data Handling: Pandas, NumPy.

Visualization: Matplotlib, Seaborn.

Preprocessing: Scikit-Learn (StandardScaler, LabelEncoder).

Deep Learning Frameworks: * PyTorch: Primary engine used for custom model building and manual training loops.

TensorFlow/Keras: Explored for high-level API comparisons and automated callbacks like EarlyStopping.

🚀 Project Workflow
1. Data Wrangling & Feature Engineering
Handled categorical encoding for features like Ship Mode, Region, and Category.

Extracted temporal features (Year, Month, Day) from Order Date.

Applied Standard Scaling to ensure numerical stability for the neural network.

2. Deep Learning Architecture (PyTorch)
Input Layer: 13 features.

Hidden Layers: Fully connected layers (128 and 32 neurons) with ReLU activation.

Regularization: Added Dropout (20%) to prevent overfitting.

Output Layer: Sigmoid activation for binary/probability classification.

3. Model Performance
The model was trained using SGD (Stochastic Gradient Descent). The final evaluation showed strong alignment between predicted results (Red X) and actual data (Green dots).

💻 How to Run
Follow these steps to set up and run the project on your local machine:

Prerequisites
Make sure you have Python installed, then install the required libraries:

Bash

pip install torch tensorflow pandas numpy matplotlib seaborn scikit-learn
Execution Steps
Clone the Repository:

Bash

git clone https://github.com/your-username/us-superstore-dl.git
cd us-superstore-dl
Dataset: Ensure the Sample - Superstore.csv file is in the project directory.

Run the Notebook: Open the .ipynb file in Jupyter Notebook or VS Code and run all cells sequentially.

Inference: The trained model is saved as us_market_model.pth (PyTorch) or can be exported via model.save() (TensorFlow).

🏆 Conclusion & Framework Comparison
This project demonstrates two different philosophies in AI:

PyTorch: Provided granular control over the training loop, allowing for custom gradient handling.
#DataScience #MachineLearning #DeepLearning #PyTorch #TensorFlow #DataVisualization #US-Superstore #Python

TensorFlow: Showcased the ease of use with the Sequential API and automated EarlyStopping logic.
