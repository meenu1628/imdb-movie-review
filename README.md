# IMDB Movie Review Sentiment Analysis (Simple RNN)

This project is an end-to-end Deep Learning application that performs Sentiment Analysis on IMDB movie reviews. It utilizes a Simple Recurrent Neural Network (RNN) built with TensorFlow/Keras to classify reviews as either **Positive** or **Negative**. The project includes a training pipeline and an interactive web application built with Streamlit.

## 📂 Project Structure

* **`main.py`**: The main Streamlit application script. It loads the saved model and provides a web interface for users to enter reviews and get real-time sentiment predictions.
* **`simplernn.ipynb`**: The Jupyter Notebook used for training the model. It handles data loading, preprocessing, model architecture definition, training, and saving the model as `simple_rnn_imdb.h5`.
* **`prediction.ipynb`**: A notebook for testing prediction logic and debugging the model without the Streamlit UI.
* **`embedding.ipynb`**: An educational notebook demonstrating how Word Embeddings and One-Hot encoding work, serving as a foundational concept for the project.
* **`requirements.txt`**: List of Python dependencies required to run the project.
* **`runtime.txt`**: Specifies the Python version (3.10.11) used for the environment.

## 🚀 Features

* **Deep Learning Model**: Uses a Simple RNN architecture effective for sequential text data.
* **Interactive UI**: A user-friendly Streamlit interface for easy testing.
* **Preprocessing**: Automatic tokenization and padding of user input to match the training data format.
* **Real-time Classification**: Instant sentiment scoring and classification (Positive/Negative).

## 🛠️ Tech Stack

* **Python**: 3.10.11
* **TensorFlow / Keras**: For building and training the Deep Learning model.
* **Streamlit**: For creating the web application.
* **NumPy**: For numerical computations.
* **Scikit-learn**: For evaluation metrics.

## ⚙️ Installation & Setup

1.  **Clone the repository** (if applicable) or download the files to your local machine.

2.  **Create a Virtual Environment** (Recommended):
    ```bash
    python -m venv venv
    ```

3.  **Activate the Virtual Environment**:
    * Windows:
        ```bash
        venv\Scripts\activate
        ```
    * Mac/Linux:
        ```bash
        source venv/bin/activate
        ```

4.  **Install Dependencies**:
    ```bash
    pip install -r requirements.txt
    ```

## 🧠 Model Training

If you wish to retrain the model or generate the `simple_rnn_imdb.h5` file from scratch:

1.  Open `simplernn.ipynb` in Jupyter Notebook or VS Code.
2.  Run all cells.
3.  This will download the IMDB dataset, train the RNN model, and save the weights to `simple_rnn_imdb.h5`.

**Model Architecture:**
* **Embedding Layer**: Vocabulary size 10,000, Output dim 128.
* **SimpleRNN Layer**: 128 units, ReLU activation.
* **Dense Layer**: 1 unit, Sigmoid activation (for binary classification).

## 🖥️ Running the Application

Once you have the `simple_rnn_imdb.h5` model file in your directory (either from running the training notebook or downloading it), you can launch the app:

```bash
streamlit run main.py
