# GraphNet-Sentry

Network intrusion detection with a hybrid of ResNet-50 and a graph neural network, in PyTorch. Each model labels a network flow record as attack or benign. The work is a set of Jupyter notebooks run on Kaggle.

## Results

Every number below is printed in a notebook in this repository.

| Dataset | Rows scored | Accuracy | Attacks caught | Benign traffic recognized | Attack share |
| :--- | ---: | ---: | ---: | ---: | ---: |
| NF-ToN-IoT, held-out test split | 231,599 | 98.55% | 99.80% | 92.48% | 82.9% |
| UNSW-NB15, validation split | 51,535 | 91.99% | 95.04% | 86.57% | 63.9% |
| UNSW-NB15, simulated quantum layer, validation split | 51,535 | 91.66% | 93.58% | 88.26% | 63.9% |

How to read them:

- **Accuracy alone is misleading on NF-ToN-IoT.** About 83% of the rows are attacks, so labeling everything an attack would already score about 83%. The benign column is the harder test: 2,985 of 39,690 benign flows were flagged as attacks.
- **The UNSW-NB15 rows were also watched after every training epoch,** so treat those two results as validation scores, not test scores.
- **There is no CICIoT-2023 result.** The files loaded in `ciciot-code.ipynb` contain only attack traffic (the notebook prints "Attack Rate: 100.00%"), so any accuracy from that run means nothing. An earlier version of this README listed 99.9%; that figure is withdrawn.

## How it works

1. **Preprocessing.** Keep the numeric columns, standardize them, and pad each record with zeros into a `3 x 64 x 64` tensor so an image network can read it. NF-ToN-IoT has 10 features per record and UNSW-NB15 has 31, so most of the tensor is padding.
2. **Backbone.** The stem and first three stages of ResNet-50, trained from scratch, followed by a 1x1 convolution that reduces 1,024 channels to 256.
3. **Graph module.** Each position in the feature map becomes a node, linked to its 9 nearest neighbors in feature space. Neighbor features are max-pooled, joined with the node's own and added back through a residual connection.
4. **Classifier.** Global average pooling and two linear layers with dropout.

```mermaid
graph LR
    A[Flow record] --> B[Standardize and pad to 3x64x64]
    B --> C[ResNet-50, stages 1 to 3]
    C --> D[Graph module, k = 9]
    D --> E[Pooling and classifier]
    E --> F{Attack or benign}
```

Training uses AdamW at a learning rate of 1e-4, a batch size of 128, 15 epochs and a stratified 80/20 split.

## Limitations

- There is no classical baseline, such as a random forest, to compare against yet.
- Each model is trained and scored on one dataset, so nothing here shows how it would do on another network.
- The quantum layer runs on PennyLane's simulator with 4 qubits, not on quantum hardware.

## Notebooks

| File | What it does |
| :--- | :--- |
| `ton-iot-code.ipynb` | Trains and tests on NF-ToN-IoT |
| `unsw-nb15-code.ipynb` | Trains and validates on UNSW-NB15 |
| `unsw-nb15-qiskit.ipynb` | The UNSW-NB15 model with a simulated 4-qubit layer |
| `ciciot-code.ipynb` | CICIoT-2023 training run on attack-only files, kept for reference |
| `03-sensory591144e75a.ipynb` | A separate experiment: the same hybrid design on 4 classes of land-cover images |

## Run it

The notebooks look for their data under `/kaggle/input`, so the simplest way is to open one on Kaggle and attach the dataset it names. To run one locally, change the paths in its configuration cell.

```bash
git clone https://github.com/srikar0805/GraphNet-Sentry.git
cd GraphNet-Sentry
pip install torch torchvision pandas pyarrow numpy scikit-learn tqdm matplotlib seaborn
```

The quantum notebook also needs `pennylane`, and reads its IBM Cloud credentials from the `IBM_CLOUD_API_KEY` and `IBM_CLOUD_CRN` environment variables.

## License

MIT
