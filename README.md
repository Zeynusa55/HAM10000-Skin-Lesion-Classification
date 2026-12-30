# HAM10000 Skin Lesion Classification

Skin lesion image classification project using deep learning models and the **HAM10000** dermoscopic image dataset. This repository contains the Google Colab notebook and a Turkish project report with experiments, comparisons, and visualizations.

## Project overview

- **Dataset:** [HAM10000 on Kaggle](https://www.kaggle.com/datasets/kmader/skin-cancer-mnist-ham10000) (10,015 dermoscopic images, 7 classes)
- **Models evaluated:** Simple CNN, EfficientNetB0, ResNet50, and DenseNet121, with several training variations
- **Techniques:** data augmentation, transfer learning, class-weight balancing, focal loss, and fine-tuning
- **Evaluation:** accuracy, macro F1, melanoma recall, confusion matrices, and Grad-CAM visualization

### Final reported evaluation

| Metric | Result |
| --- | ---: |
| Test accuracy | 80.08% (800/999) |
| Test macro F1 | 0.5841 |
| Test melanoma recall | 70.59% (72/102) |

The report notes that the test set had been examined earlier, so these numbers should **not** be treated as independent external validation or evidence of clinical readiness.

## Repository files

- [`Cilt_Lezyonu_Siniflandirma.ipynb`](Cilt_Lezyonu_Siniflandirma.ipynb): Google Colab notebook, including code and saved visual outputs.
- [`HAM10000_Proje_Raporu.pdf`](HAM10000_Proje_Raporu.pdf): 15-page Turkish report on the project and relevant literature.
- [`requirements.txt`](requirements.txt): main Python packages used.

## Running the notebook

1. Open the `.ipynb` file with [Google Colab](https://colab.research.google.com/).
2. Select a GPU runtime if available (the original experiment used a T4 GPU).
3. Run the installation and dataset-download cells. The notebook retrieves the dataset with `kagglehub`.
4. Execute the notebook cells in order to preprocess data, train models, and evaluate results.
5. **Google Drive paths are specific to the original Colab environment.** To save or reload trained `.keras` models, update `/content/drive/MyDrive/CiltLezyonuProjesi/` to your own Drive location. The model weight files are not included in the repository.

> **Disclaimer:** This is an educational research project, not a medical diagnostic tool. Model predictions must not be used to make clinical decisions.

## Author

Zeynep Nur Şahin  
Artificial Intelligence and Data Engineering, Atatürk University
