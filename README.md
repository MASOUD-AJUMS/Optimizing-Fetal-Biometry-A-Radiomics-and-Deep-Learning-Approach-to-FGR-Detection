# Radiomics-Guided Frame Selection and Attention-Based Segmentation for Fetal Biometry in Ultrasound Imaging

Code for two preliminary steps of fetal biometry on blind-sweep ultrasound: selecting frames that are suitable for abdominal circumference (AC) measurement, and segmenting the fetal abdomen.

## Data

The public ACOUSLIC-AI training set (DOI: [10.5281/zenodo.11005383](https://doi.org/10.5281/zenodo.11005383)): 300 cases from three Public Health Units in Sierra Leone. The study data are on [Google Drive](https://drive.google.com/file/d/1fuu0jpTh3FLOcfhDMefi_QAP2sqVy9IZ/view?usp=drive_link).

| Task | Training (80%) | Validation (10%) | Test (10%) |
|---|---|---|---|
| Classification (1,865 frames: 933 optimal, 932 non-optimal) | 1,491 | 187 | 187 |
| Segmentation (2,141 frames) | 1,712 | 214 | 215 |

Both datasets were divided at random **by frame**, not by patient.

## Methods

**Frame classification.** Radiomic features are extracted from the expert-annotated abdominal region. Nine feature-selection or dimensionality-reduction methods are combined with eleven classifiers. Combinations with any cross-validated metric below 50% are excluded. The final model is chosen by mean five-fold cross-validated accuracy on the training partition.

**Segmentation.** A residual U-Net (`Attention_ResUNet`) is trained on 128×128 images for up to 150 epochs with a batch size of 16 and the Adam optimizer (initial learning rate 0.001). Random horizontal flips are applied to each image and its mask together. The validation frames are used to reduce the learning rate and to select the best checkpoint. The test frames are used only for the final evaluation.

## Results reported in the manuscript

| Task | Evaluated on | Accuracy | Precision | Recall | F1-score | Other |
|---|---|---|---|---|---|---|
| Classification (histogram-based gradient boosting + variance threshold) | 187 test frames | 90.37% | 91.30% | 89.36% | 90.32% | AUC 97.33% |
| Segmentation | 215 test frames | 99.52% | 98.35% | 98.33% | 98.34% | IoU 96.13%, specificity 99.73% |

Classification precision, recall and F1-score are for the optimal class. Because the data were divided by frame, frames of one patient can be in more than one partition, and the results may be optimistic for new patients.

## How to run

The segmentation notebook was written for TensorFlow 2.10.1, which needs Python 3.7–3.10.

```bash
git clone https://github.com/MASOUD-AJUMS/Optimizing-Fetal-Biometry-A-Radiomics-and-Deep-Learning-Approach-to-FGR-Detection.git
cd Optimizing-Fetal-Biometry-A-Radiomics-and-Deep-Learning-Approach-to-FGR-Detection
pip install "tensorflow==2.10.1" "numpy<1.24" "scikit-learn<1.6" pandas catboost "opencv-python<4.9" SimpleITK "scikit-image<0.22" matplotlib seaborn openpyxl notebook
```

Set the data paths in each notebook, then run:

1. `Frame Classification Using Machine Learning/hybrid model with feature exteract.ipynb`: frame classification
2. `Automated Segmentation of the Fetal Abdomen/test_segment.ipynb`: segmentation
3. `Automated Segmentation of the Fetal Abdomen/circumference.ipynb`: AC from the segmentation masks. AC accuracy was not evaluated in the manuscript.

The two SHAP notebooks (random forest and XGBoost) also need `shap` and `xgboost`.

The two `*ellipse_circumferences.xlsx` files were computed on 128×128 masks, so their values are not true millimeters.

## Contributing

Pull requests and issues are welcome.
