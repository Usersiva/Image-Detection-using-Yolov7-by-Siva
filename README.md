# Road Damage Detection Using YOLOv7

A computer vision project that uses the YOLOv7 object detection model to identify potholes and road damage from images. This project was developed as part of my postgraduate final-year project.

## Project Overview

Road damage, especially potholes, can affect road safety and vehicle condition. Detecting damaged road surfaces from images can help make road inspection more efficient.

This project explores an object-detection approach using **YOLOv7** and a pothole detection dataset. The model is trained to identify potholes in road images and produce bounding-box predictions.

## Objectives

- Explore deep-learning-based object detection for road damage identification.
- Prepare and use a labelled pothole image dataset.
- Train a YOLOv7 model using transfer learning.
- Evaluate model performance using precision, recall and mean Average Precision (mAP).

## Technology Stack

| Area | Tools / Technologies |
|---|---|
| Programming language | Python |
| Deep learning framework | PyTorch |
| Object detection | YOLOv7 (YOLOv7-E6E configuration) |
| Data handling | Pandas, OpenDatasets |
| Development environment | Google Colab / Jupyter Notebook |
| Training hardware recorded in notebook | NVIDIA T4 GPU |

## Repository Structure

```text
Image-Detection-using-Yolov7-by-Siva/
├── RDD.ipynb
├── RDD_Documentaion_by_Siva.pdf
├── RDD_Presentaion_by_Siva.pptx
└── README.md
```

- **RDD.ipynb** – notebook containing the dataset preparation and model-training workflow.
- **RDD_Documentaion_by_Siva.pdf** – project documentation.
- **RDD_Presentaion_by_Siva.pptx** – project presentation.

## Dataset

The project uses the [Pothole Detection Dataset on Kaggle](https://www.kaggle.com/datasets/rajdalsaniya/pothole-detection-dataset).

The notebook references training and validation image directories:

- `pothole-detection-dataset/train/images`
- `pothole-detection-dataset/valid/images`

Download the dataset from Kaggle and arrange it according to the paths and dataset configuration in the notebook before running training.

## Model and Training

The notebook uses the YOLOv7-E6E model configuration and pretrained weights. The recorded training command is:

```bash
python yolov7/train_aux.py \
  --batch 8 \
  --cfg cfg/training/yolov7-e6e.yaml \
  --epochs 5 \
  --data ./data.yaml \
  --weights yolov7/yolov7-e6e.pt \
  --device 0 \
  --entity 'yolov7-R' \
  --project 'yolov7-R' \
  --name 'run1'
```

Recorded training settings:

| Parameter | Value |
|---|---|
| Model configuration | YOLOv7-E6E |
| Epochs | 5 |
| Batch size | 8 |
| Image size | 640 |
| Compute device | GPU (NVIDIA T4, as recorded in notebook) |
| Run output | `yolov7-R/run1` |

The notebook uses the YOLOv7 implementation available at [RD191295/yolov7](https://github.com/RD191295/yolov7).

## Recorded Evaluation Results

The notebook records the following evaluation metrics:

| Metric | Result |
|---|---:|
| Precision | 83.33% |
| Recall | 60.00% |
| mAP@0.5 | 67.04% |
| mAP@0.5:0.95 | 30.68% |

**Evaluation note:** The recorded validation run contains 16 images and 25 labels. These results should therefore be treated as an initial project evaluation, not as a measure of performance across all real-world road conditions. More validation data and additional training experiments would be needed for a stronger assessment.

## How to Run

The main workflow is provided in the Jupyter notebook.

1. Open [Google Colab](https://colab.research.google.com/) or a Jupyter environment with GPU support.
2. Open `RDD.ipynb`.
3. Download the Kaggle dataset and configure the dataset paths as shown in the notebook.
4. Follow the notebook cells to install dependencies, prepare the data and obtain the YOLOv7 code and model weights.
5. Run the notebook cells in order to train and evaluate the model.

Training requires a compatible Python environment and sufficient GPU memory. The exact dependency versions and setup steps should be taken from the notebook and the YOLOv7 implementation referenced above.

## Future Improvements

- Train for more epochs and experiment with suitable hyperparameters.
- Evaluate on a larger and more diverse road-damage dataset.
- Improve detection performance for different lighting, weather and road conditions.
- Include additional road-damage categories where suitable labelled data is available.
- Explore real-time inference on images or video.

## References

- [Pothole Detection Dataset – Kaggle](https://www.kaggle.com/datasets/rajdalsaniya/pothole-detection-dataset)
- [YOLOv7 implementation used in the notebook](https://github.com/RD191295/yolov7)
- [YOLOv7 research paper](https://arxiv.org/abs/2207.02696)

## Author

**Siva Kona**

Postgraduate Final-Year Project – Road Damage Detection Using YOLOv7

---

If you find this project useful or have suggestions for improvement, feel free to explore the repository and share your feedback.
