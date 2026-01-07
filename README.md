# GraphNet-Sentry 🛡️
### Hybrid ResNet + GNN Intrusion Detection System for IoT

[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Network Security](https://img.shields.io/badge/Cybersecurity-IDS-blue?style=for-the-badge)](https://en.wikipedia.org/wiki/Intrusion_detection_system)

**GraphNet-Sentry** is a state-of-the-art **Hybrid Intrusion Detection System (NI-IDS)** designed to secure modern IoT ecosystems. It leverages a novel deep learning architecture that combines **ResNet-50** for spatial feature extraction with **Graph Neural Networks (GNN)** to capture complex topological dependencies in network traffic flows.

By transforming raw tabular network data into Multi-Channel Images, GraphNet-Sentry applies advanced Computer Vision techniques to cybersecurity, achieving near-perfect detection rates on modern datasets.

---

## 🚀 Key Features

*   **Hybrid Architecture**: Fuses the feature extraction power of **ResNet-50** (CNN) with the relational modeling of **GNNs** (Grapher module).
*   **Tabular-to-Image Transformation**: Implements a high-throughput pipeline to convert 1D network flow vectors into 3-channel **64x64 images**, enabling the use of powerful vision backbones.
*   **Latent Graph Construction**: Dynamically builds graphs in the feature space using k-Nearest Neighbors (k-NN) to model relationships between different traffic patterns.
*   **Multi-Dataset Validation**: Benchmarked against **CICIOT-2023**, **UNSW-NB15**, and **TON-IoT** datasets.

## 📊 Performance Benchmarks

 GraphNet-Sentry consistently outperforms traditional ML baselines (Random Forest, SVM) and standard CNNs.

| Dataset | Accuracy | Precision | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: |
| **CICIOT-2023** | **99.9%** | 99.9% | 99.9% | 99.9% |
| **UNSW-NB15** | **91.99%** | 92.61% | 95.04% | 93.81% |
| **TON-IoT** | *In Progress* | - | - | - |

*(Metrics based on binary classification: Attack vs. Benign)*

---

## 🧠 Model Architecture

The system operates in three main stages:

1.  **Preprocessing**: Raw CSV traffic logs are cleaned, normalized (StandardScaler), and reshaped into `(Batch, 3, 64, 64)` tensors.
2.  **Backbone (ResNet-50)**: Extracts hierarchical spatial features from the "traffic images".
3.  **Grapher Module (GNN)**: 
    *   Takes the feature map from the CNN bottleneck.
    *   Constructs a graph where nodes are pixels/features and edges represent similarity (k-NN).
    *   Aggregates neighbor information to refine feature representation.
4.  **Classification Head**: A fully connected layer outputs the final probability (Benign/Attack).

```mermaid
graph LR
    A[Raw Traffic Data] --> B(Preprocessing & Image Conversion)
    B --> C[ResNet-50 Backbones]
    C --> D[GNN Grapher Module]
    D --> E[Global Pooling & Classifier]
    E --> F{Prediction}
```

## 🛠️ Installation

### Prerequisites
*   Python 3.8+
*   PyTorch (CUDA supported recommended)

### Setup
```bash
# Clone the repository
git clone https://github.com/srikar0805/GraphNet-Sentry.git
cd GraphNet-Sentry

# Install dependencies
pip install torch torchvision pandas numpy scikit-learn tqdm matplotlib seaborn
```

## 💻 Usage

The project is structured as a series of Jupyter Notebooks for reproducibility.

1.  **CICIOT-2023**: Run `ciciot-code.ipynb` to train and evaluate on the massive CICIOT dataset.
2.  **UNSW-NB15**: Run `unsw-nb15-code.ipynb` for benchmarking on the UNSW-NB15 dataset.

*Note: Ensure you have the datasets downloaded and paths configured in the `CONFIGURATION` section of each notebook.*

## 📂 Project Structure

```
GraphNet-Sentry/
├── ciciot-code.ipynb       # Training pipeline for CICIOT-2023
├── unsw-nb15-code.ipynb    # Training pipeline for UNSW-NB15
├── ton-iot-code.ipynb      # Experiments on TON-IoT
├── 03-sensory...ipynb      # Exploratory Data Analysis
└── README.md               # Documentation
```

## 🤝 Contributing

Contributions are welcome! Please fork the repository and submit a Pull Request.

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
