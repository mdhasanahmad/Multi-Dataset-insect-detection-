# 🦋 HAF-Net
### Hierarchical Adaptive Evidence Fusion With Multi-Scale Region-Graph Reasoning for Robust Agricultural Insect Recognition

<p align="center">
  <strong>Hierarchical Learning · Adaptive Reasoning · Evidence Fusion</strong>
</p>

<p align="center">
  A multi-component deep learning framework for agricultural insect recognition, evaluated across five datasets through dataset-specific experiments, component-wise ablations, and cross-dataset evaluation.
</p>

---

<!-- Optional animated banner:
     Add your own project animation at assets/hafnet-banner.gif
-->
<p align="center">
  <img src="assets/hafnet-banner.gif" width="90%" alt="HAF-Net animated project overview">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Research-Deep%20Learning-blueviolet">
  <img src="https://img.shields.io/badge/Domain-Agricultural%20AI-green">
  <img src="https://img.shields.io/badge/Backbone-ConvNeXt--Small-blue">
  <img src="https://img.shields.io/badge/Evaluation-5%20Datasets-orange">
  <img src="https://img.shields.io/badge/Framework-PyTorch-red">
</p>

---

## ✨ Overview

Agricultural insect recognition is an important computer vision task for monitoring crop pests and supporting intelligent agricultural systems. However, recognizing insects in complex agricultural environments can be challenging because of variations in appearance, scale, background, and visual characteristics.

**HAF-Net (Hierarchical Adaptive Evidence Fusion Network)** is a deep learning framework designed for agricultural insect recognition. It combines hierarchical feature representation, adaptive feature processing, region-level reasoning, and evidence fusion to learn complementary visual information.

The proposed framework is evaluated using five agricultural insect datasets. The experimental study includes independent dataset-specific evaluation, ten-fold performance analysis, component-wise ablation experiments, and cross-dataset evaluation.

### 🔑 Key Features

- **Hierarchical feature learning:** Extracts visual representations at multiple feature levels.
- **Adaptive multi-scale feature aggregation:** Combines complementary feature representations.
- **Adaptive routing and experts:** Supports adaptive feature processing.
- **Region discovery:** Identifies informative image regions.
- **Region graph reasoning:** Models relationships between discovered regions.
- **Global contextual modeling:** Captures broader contextual information.
- **Quality-aware gating:** Supports quality-aware feature selection and fusion.
- **Hierarchical evidence fusion:** Integrates complementary information for final recognition.
- **Comprehensive evaluation:** Includes five datasets, ablation experiments, and cross-dataset testing.

---

## 🧠 HAF-Net Architecture

The architecture integrates multiple complementary components to construct a hierarchical representation for insect recognition.

### Conceptual Architecture

```mermaid
flowchart TD
    A["Input Insect Image"] --> B["ConvNeXt-Small Backbone"]
    B --> C["Hierarchical Feature Representations"]
    C --> D["AMFA: Adaptive Multi-scale Feature Aggregation"]
    D --> E["Adaptive Router / Experts"]
    E --> F["Region Discovery"]
    F --> G["Region Graph Reasoning"]
    D --> H["Global Context Modeling"]
    G --> I["Quality-aware Gating"]
    H --> I
    I --> J["Hierarchical Evidence Fusion"]
    J --> K["Classification Head"]
    K --> L["Predicted Insect Class"]
```

*Note: This is a conceptual overview of the principal components, not a layer-by-layer computational graph.*

### Major Components

| Component | Role |
|---|---|
| ConvNeXt-Small | Hierarchical visual feature extraction |
| AMFA | Adaptive multi-scale feature aggregation |
| Router/Experts | Adaptive feature processing |
| Region Discovery | Discovery of informative image regions |
| Region Graph | Relational reasoning between regions |
| Global Context | Global contextual representation |
| Quality Gate | Quality-aware feature gating |
| Evidence Fusion | Integration of complementary representations |
| Classification Head | Final insect-category prediction |

---

## 📚 Datasets

HAF-Net is evaluated on **five agricultural insect datasets** to investigate its recognition performance across different data sources.

| No. | Dataset |
|---:|---|
| 1 | Insect Dataset |
| 2 | Paddy Field Pest Image Dataset |
| 3 | Potato Pests Dataset |
| 4 | Tomato Pest Image Dataset |
| 5 | CottonPest-BD |

Each dataset is treated as a separate experimental benchmark with its own dataset-specific evaluation.

### Dataset-specific Evaluation

The experimental protocol includes:

- Dataset-specific training and testing.
- Ten-fold performance evaluation.
- Comparison with baseline deep learning models.
- Evaluation using multiple classification metrics.
- Statistical analysis of fold-wise results.
- Component-wise ablation experiments.

> **Dataset availability:** Please consult the original dataset providers for access conditions, licensing, and usage requirements. Dataset redistribution is subject to their respective licenses.

---

## 🧪 Experimental Evaluation

The evaluation is designed to examine HAF-Net from multiple perspectives.

### 1. Dataset-specific Evaluation

Each of the five datasets is evaluated independently to examine recognition performance under its own experimental setting.

### 2. Ten-fold Evaluation

Ten-fold evaluation is used to examine performance variation across different data partitions. Fold-wise results are retained for statistical comparisons.

### 3. Cross-dataset Evaluation

Cross-dataset experiments investigate whether a model trained on a source dataset can recognize images from an independent target dataset.

The evaluation follows a source-to-target protocol:

```mermaid
flowchart LR
    A["Source Dataset"] --> B["Train HAF-Net"]
    B --> C["Trained Model"]
    C --> D["Independent Target Dataset"]
    D --> E["Evaluate Without Retraining"]
    E --> F["Cross-dataset Performance"]
```

The target dataset is evaluated without retraining or fine-tuning the source-trained model.

### 4. Performance Metrics

The evaluation considers the following classification metrics:

- Accuracy
- Precision
- Recall
- F1-score
- Cohen's Kappa
- Matthews Correlation Coefficient (MCC)

Where applicable, macro-averaged metrics are used to provide a more informative evaluation under class imbalance.

---

## 🔬 Ablation Study

A component-wise ablation study is conducted to investigate the contribution of the major HAF-Net components.

Six architectural variants are constructed by removing one component at a time. The complete HAF-Net architecture is included as the reference model.

| Model Variant | Removed Component |
|---|---|
| HAF-Net w/o Global Context | Global Context |
| HAF-Net w/o Region Graph | Region Graph |
| HAF-Net w/o Region Discovery | Region Discovery |
| HAF-Net w/o Router/Experts | Router/Experts |
| HAF-Net w/o Quality Gate | Quality Gate |
| HAF-Net w/o AMFA | Adaptive Multi-scale Feature Aggregation |
| **Full HAF-Net** | **None** |

### Ablation Objectives

The ablation experiments investigate:

1. The contribution of global contextual information.
2. The importance of region-level relational reasoning.
3. The role of region discovery in visual representation learning.
4. The contribution of adaptive routing and expert processing.
5. The effect of quality-aware feature gating.
6. The contribution of adaptive multi-scale feature aggregation.

The results are interpreted based on the measured performance of each variant rather than assuming that every component provides an improvement.

---

## 📊 Results

### Dataset-wise Performance

The following table summarizes the previously reported HAF-Net accuracy figures. Please verify these against the final experimental result files before publication.

| Dataset | Accuracy |
|---|---:|
| Insect Dataset | 99.42% |
| Paddy Field Pest Image Dataset | 99.22% |
| Potato Pests Dataset | 99.83% |
| Tomato Pest Image Dataset | 99.22% |
| CottonPest-BD | 99.90% |

*These are reported figures, not independently revalidated results in this README. Include the corresponding confidence intervals, fold-wise standard deviations, and evaluation details in the final results tables.*

### Detailed Results

For a complete research presentation, add separate tables for:

- Comparison with baseline models.
- Ten-fold performance.
- Cross-dataset evaluation.
- Component-wise ablation results.
- Statistical significance analysis.
- Computational efficiency.

---

## 🔍 Model Interpretability

Grad-CAM++ is used to visualize image regions associated with the model's classification decisions.

These visualizations provide qualitative insight into the spatial information associated with predictions.

Suggested visualization layout:

```text
Original Image | Ground Truth | HAF-Net Prediction | Grad-CAM++ Heatmap
```

Add actual examples to the repository under:

```text
assets/
└── interpretability/
    ├── insect_example_01.png
    ├── insect_example_02.png
    └── insect_example_03.png
```

---

## ⚙️ Implementation

### Framework and Environment

The implementation uses a PyTorch-based deep learning workflow.

| Component | Implementation |
|---|---|
| Deep learning framework | PyTorch |
| Feature extraction backbone | ConvNeXt-Small |
| Image processing | Computer vision preprocessing |
| Evaluation | Ten-fold and independent testing |
| Statistical analysis | Fold-wise statistical comparison |
| Visualization | Grad-CAM++ |

### Hardware

Experiments should be run on a CUDA-compatible GPU. The NVIDIA Tesla T4 is a suitable environment for reproducing the implementation, subject to the model configuration and available memory.

### Installation

```bash
git clone https://github.com/mdhasanahmad/HAF-Net.git
cd HAF-Net

pip install -r requirements.txt
```

### Dataset Preparation

Organize the datasets according to the directory structure expected by the corresponding training scripts.

An illustrative layout is:

```text
datasets/
├── Insect/
├── Paddy_Field_Pest/
├── Potato_Pests/
├── Tomato_Pest/
└── CottonPest-BD/
```

The actual directory and class organization should follow the dataset preprocessing code.

### Training and Evaluation

The exact commands depend on the scripts included in the repository. Once the scripts are finalized, document the corresponding commands here.

For example:

```bash
python train.py
python evaluate.py
python ablation.py
```

*These are illustrative commands. Replace them with the actual executable script names and arguments in the repository.*

---

## 📁 Repository Structure

```text
HAF-Net/
│
├── assets/
│   ├── hafnet-banner.gif
│   ├── architecture.png
│   └── interpretability/
│
├── datasets/
│   ├── Insect/
│   ├── Paddy_Field_Pest/
│   ├── Potato_Pests/
│   ├── Tomato_Pest/
│   └── CottonPest-BD/
│
├── models/
│   ├── backbone.py
│   ├── amfa.py
│   ├── region_discovery.py
│   ├── region_graph.py
│   ├── router_experts.py
│   ├── quality_gate.py
│   └── hafnet.py
│
├── experiments/
│   ├── dataset_evaluation/
│   ├── cross_dataset/
│   └── ablation/
│
├── results/
│   ├── dataset_results/
│   ├── cross_dataset_results/
│   └── ablation_results/
│
├── requirements.txt
├── train.py
├── evaluate.py
├── ablation.py
└── README.md
```

*This is a suggested organization. Adjust it to match the files actually included in the repository.*

---

## 📈 Reproducibility

For reproducible experimentation, the repository should provide:

- Random seed configuration.
- Dataset-specific split information.
- Training and validation configurations.
- Model checkpoints, where redistribution is permitted.
- Fold-wise evaluation results.
- Ablation configurations.
- Cross-dataset evaluation settings.
- Statistical analysis scripts.

For fair comparisons, all models should use consistent data splits and evaluation protocols wherever applicable.

---

## 📄 Research Paper

**HAF-Net: Hierarchical Adaptive Evidence Fusion Network for Agricultural Insect Recognition**

Publication target: IEEE Transactions on AgriFood Electronics.

*Add the final publication DOI, manuscript link, or preprint URL when available.*

---

## 📖 Citation

If you use this work in your research, please cite the corresponding paper once the publication details are available.

```bibtex
@article{hasan2026hafnet,
  title={HAF-Net: Hierarchical Adaptive Evidence Fusion Network for Agricultural Insect Recognition},
  author={Hasan, MD and others},
  journal={IEEE Transactions on AgriFood Electronics},
  year={2026},
  note={Manuscript}
}
```

*Replace the author list, journal information, and year with the final bibliographic details before using this citation.*

---

## ⚖️ License

Add the license applicable to this repository and verify that it is compatible with the licenses of the datasets and third-party code used in the project.

---

## 🙏 Acknowledgements

We acknowledge the researchers and dataset contributors who made the agricultural insect image datasets available for research.

---

<p align="center">
  <strong>HAF-Net</strong>
  <br>
  Hierarchical Learning. Adaptive Reasoning. Evidence Fusion.
  <br><br>
  <sub>Advancing intelligent agricultural insect recognition through hierarchical visual learning.</sub>
</p>
