# Dogs vs. Cats Classification

A Deep Learning project that uses Convolutional Neural Networks (CNNs) to classify images of dogs and cats. This project demonstrates an end-to-end workflow from data ingestion to model training and evaluation using TensorFlow and Keras.

## 🚀 Features
- **Data Pipeline**: Automated downloading and splitting of the Microsoft Cats vs. Dogs dataset.
- **Data Processing**: Image resizing, normalization, and batching.
- **Model Architecture**: Custom CNN architecture with Convolutional, Max Pooling, Bench Normalization, and Dropout layers.
- **Performance**: Tracks accuracy and loss metrics during training.

## 🛠️ Tech Stack
- **Python 3.11+**
- **TensorFlow / Keras**
- **Matplotlib** (for visualization)
- **Hugging Face Datasets** (for data acquisition)

## 📂 Project Structure
```
├── importdataset.ipynb  # Script to download and prepare the dataset
├── main.ipynb           # Main training and evaluation notebook
├── pyproject.toml       # Dependency configuration
└── README.md            # Project documentation
```

## ⚡ Getting Started

### Prerequisites
Ensure you have Python installed. This project uses `uv` for dependency management, but standard `pip` works as well.

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd dogs-vs-cat-classification
   ```

2. **Install Dependencies**
   ```bash
   pip install tensorflow matplotlib datasets
   # OR if using uv
   uv sync
   ```

### Usage

1. **Prepare the Data**
   Open and run `importdataset.ipynb`. This will download the dataset and organize it into `train/` and `test/` directories.

2. **Train the Model**
   Open and run `main.ipynb` to train the CNN model.

## 📊 Results
The model trains for 10 epochs (configurable) and displays training/validation accuracy and loss graphs to help identify overfitting or underfitting.

## 📝 License
This project is open source and available under the MIT License.
