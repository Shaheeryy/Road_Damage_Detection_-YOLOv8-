# Road Damage Detection using YOLOv8 🛣️🔍

An end-to-end computer vision project leveraging the **YOLOv8** framework to detect and classify road damage types from the **Road Damage Dataset 2022 (RDD2022)**. This project focuses on automated infrastructure inspection to help identify road anomalies (cracks, potholes, etc.) efficiently.

---

## 📌 Project Overview
This repository contains a Jupyter Notebook implementing data preparation, model validation, and metrics evaluation for road damage detection. Automated damage detection enables municipal and state agencies to perform cost-effective road condition audits using dashcam or vehicle-mounted camera footage.

---

## 🎯 Target Classes & Damage Types
The model is trained to detect the following road distress types:
* **Longitudinal Crack** (Class `0`) - Cracks parallel to the direction of travel.
* **Transverse Crack** (Class `1`) - Cracks perpendicular to the direction of travel.
* **Alligator Crack** (Class `2`) - Interconnecting cracks resembling alligator skin, indicating structural fatigue.
* **Other Corruption** (Class `3`) - Miscellaneous surface blemishes or damage.
* **Pothole** (Class `4`) - Bowl-shaped depressions in the road surface.

---

## 📊 Dataset: RDD-2022
The project utilizes the splits of the global **Road Damage Dataset 2022 (RDD2022)**. 
- **Training Labels Summary**:
  - Longitudinal Crack: 18,201 instances
  - Transverse Crack: 8,386 instances
  - Alligator Crack: 7,527 instances
  - Other Corruption: 7,554 instances
  - Pothole: 4,628 instances

---

## ⚡ Model & Performance Metrics
We utilize the **YOLOv8 Nano (`yolov8n`)** architecture from Ultralytics as the base model for real-time inference suitability.

### Validation Results (on GPU/Tesla P100):
| Metric | Value |
| :--- | :---: |
| **Precision** | `0.590` |
| **Recall** | `0.515` |
| **F1-Score** | `0.550` |
| **mAP@50** | `0.544` |
| **mAP@50-95** | `0.287` |

#### Detailed Performance per Class:
* **Alligator Crack**: Precision `0.626`, Recall `0.576`, mAP@50 `0.618`
* **Other Corruption**: Precision `0.609`, Recall `0.702`, mAP@50 `0.720`
* **Longitudinal Crack**: Precision `0.592`, Recall `0.481`, mAP@50 `0.503`
* **Transverse Crack**: Precision `0.573`, Recall `0.487`, mAP@50 `0.498`
* **Pothole**: Precision `0.549`, Recall `0.328`, mAP@50 `0.381`

---

## 🚀 Getting Started

### Prerequisites
Make sure Python 3.8+ is installed on your system. Install the required dependencies:
```bash
pip install ultralytics pyyaml torch torchvision
```

### Usage
1. Open the Jupyter Notebook:
   ```bash
   jupyter notebook deep_learning_project_road.ipynb
   ```
2. Configure the dataset path (`DATASET_PATH`) in the notebook to match your local or Kaggle setup.
3. Run the cells to initialize the YOLOv8 model, prepare the dataset YAML configuration, and run validation.

---

## 🛠️ Technology Stack
- **Framework**: [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics)
- **Deep Learning**: PyTorch
- **Data Configuration**: YAML
- **Environment**: Kaggle Notebook / Jupyter Lab with GPU support
