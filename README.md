# ARD-Net: Adaptive Reliability-Driven Network

### Deep Learning-Based Glioma Segmentation in Intraoperative Ultrasound Images

**ARD-Net** is a deep learning research project focused on automated brain tumor segmentation in intraoperative ultrasound (iUS) images using the **BraTioUS dataset**. The project explores a reliability-driven attention-residual architecture that integrates multi-scale feature extraction, adaptive attention mechanisms, boundary refinement and hybrid loss optimization for medical image segmentation.

---

##  Project Overview

Intraoperative ultrasound provides real-time imaging during brain tumor surgery. However, ultrasound images present challenges such as speckle noise, low contrast, anatomical variability and indistinct tumor boundaries.

This project investigates a deep learning framework designed to address these challenges through adaptive feature refinement, multi-scale attention and reliability-guided learning.

The proposed ARD-Net architecture is evaluated alongside multiple established segmentation architectures to study their performance on intraoperative ultrasound data.

## Dataset

**BraTioUS – Brain Tumor Intraoperative Ultrasound Dataset**

- 1,669 B-mode intraoperative ultrasound images.
- Data collected from 142 glioma patients.
- Images acquired across multiple clinical centres.
- Includes corresponding tumor segmentation masks.

The project uses NIfTI-based medical imaging data and incorporates preprocessing, normalization and patient-level data splitting in the proposed model pipeline.

*Note: The dataset is not included in this repository. Users must obtain it separately and comply with its access and usage conditions.*

## Proposed Architecture: ARD-Net

The proposed architecture combines an EfficientNet-B4 encoder with attention-based feature processing and a residual decoder.

### Key Architectural Components

- **EfficientNet-B4 Encoder:** Extracts hierarchical image features.
- **CBAM Attention:** Applies channel and spatial attention.
- **URAM (Ultrasound Reliability Attention Module):** Focuses on reliability-aware feature refinement.
- **MTCF-FPN:** Supports multi-scale feature fusion.
- **Dual Attention Gates:** Refine skip connections.
- **ATBRM:** Contributes to attention-based boundary refinement.
- **Residual Decoder:** Supports feature reconstruction and segmentation.
- **RAD, USF_UQ and LCRF:** Additional components within the proposed reliability and refinement framework.
- **Deep Supervision:** Supports learning across multiple decoder stages.

### Model Workflow

```text
BraTioUS Ultrasound Images
          |
          ▼
  Image Preprocessing
          |
          ▼
  2.5D Slice Generation
          |
          ▼
 EfficientNet-B4 Encoder
          |
          ▼
 Adaptive Attention Modules
          |
          ▼
 Multi-Scale Feature Fusion
          |
          ▼
   Residual Decoder
          |
          ▼
   Tumor Segmentation
          |
          ▼
 Quantitative & Qualitative
       Evaluation
```

##  Methodology

The proposed pipeline includes:

1. Dataset preparation and patient-level splitting.
2. NIfTI image loading and normalization.
3. 2.5D slice generation.
4. Medical image augmentation.
5. Custom PyTorch dataset and data loaders.
6. ARD-Net architecture implementation.
7. Hybrid loss-based optimization.
8. Model training and checkpoint management.
9. Quantitative and qualitative evaluation.
10. Statistical analysis and ablation studies.
11. Uncertainty visualization and robustness testing.
12. End-to-end inference pipeline.

### Loss Optimization

The proposed model incorporates a hybrid loss formulation involving:

- Dice Loss
- Tversky Loss
- Focal Loss
- Binary Cross-Entropy (BCE)
- Boundary Loss

### Training Strategy

The training pipeline incorporates:

- AdamW optimizer
- Cosine Annealing learning rate scheduler
- Mixed precision training
- Gradient accumulation
- Early stopping configuration
- Stochastic Weight Averaging (SWA)

##  Baseline Model Comparison

A separate experimental notebook implements and evaluates multiple segmentation architectures for comparative analysis.

| Architecture | Description |
|---|---|
| U-Net | Standard encoder-decoder architecture |
| Attention U-Net | Attention-guided skip connections |
| Residual U-Net | Residual feature learning |
| UNet++ | Nested skip connections |
| nnU-Net | nnU-Net-style segmentation baseline |
| Attention nnU-Net | Attention-enhanced nnU-Net variant |
| ARD-Net | Proposed architecture |

The comparison framework examines segmentation performance using quantitative metrics and qualitative prediction visualizations.

## Evaluation Metrics

The project incorporates the following evaluation measures:

- Dice Similarity Coefficient (DSC)
- Intersection over Union (IoU)
- Precision
- Recall
- Specificity
- F1-Score
- Surface Dice
- Hausdorff Distance (HD95)
- Average Symmetric Surface Distance (ASSD)

Additional analysis includes confidence intervals, statistical evaluation, error analysis, uncertainty visualization and ablation studies.

### Notebooks

**1. BraTioUS_Final_Project.ipynb**

Contains the proposed ARD-Net implementation, data preprocessing, 2.5D training pipeline, attention modules, loss optimization, evaluation, ablation studies and inference experiments.

**2. Comparative_Analysis_Of_Baseline_Models.ipynb**

Contains the implementation, training and evaluation of baseline segmentation architectures, including U-Net, Attention U-Net, Residual U-Net, UNet++, nnU-Net and Attention nnU-Net.

## Technologies & Tools

- Python
- PyTorch
- NumPy
- Pandas
- OpenCV
- Nibabel
- SimpleITK
- Albumentations
- Scikit-image
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab

## Execution & Reproducibility

The notebooks are designed for execution in Google Colab with GPU acceleration.

To run the project:

1. Clone or download this repository.
2. Open the required notebook in Google Colab.
3. Install the dependencies specified in the notebook.
4. Obtain the BraTioUS dataset separately.
5. Upload or mount the dataset through Google Drive.
6. Update the dataset paths according to your environment.
7. Execute the notebook cells sequentially.

**Note:** Training requires appropriate computational resources, preferably a CUDA-enabled GPU. Dataset paths and configurations may need adjustment depending on the execution environment.

## Research Scope

This project explores the application of adaptive attention, residual learning and multi-scale feature refinement for medical image segmentation, with particular emphasis on the challenges associated with intraoperative ultrasound imaging.

Potential future directions include improved generalization, computational optimization, external validation and further investigation of reliability-aware segmentation.

## Disclaimer

This project is intended for academic research and educational purposes. The proposed framework is experimental and has not been clinically validated. It should not be used as a substitute for professional medical judgment or clinical diagnosis.

## Author

Developed as an academic research project focusing on deep learning and medical image segmentation.

**Research Area:** Deep Learning | Medical Image Analysis | Computer Vision | Biomedical AI
