# OsteoAI

Early Osteoporosis Detection using Deep Learning

This project uses transfer learning (MobileNetV2) to classify X-ray images into Normal, Osteopenia, or Osteoporosis.

It includes a Flask web application that allows users to upload images, view predictions with confidence scores, generate Grad-CAM explainability heatmaps, and produce a professional patient report with AI-generated recommendations.

## Structure

```
OsteoAI/
│
├── dataset/
│   ├── train/
│   │   ├── Normal/
│   │   ├── Osteopenia/
│   │   ├── Osteoporosis/
│   │
│   ├── val/
│   └── test/
│
├── models/
│   └── best_model.h5
│
├── static/
│   ├── uploads/
│   ├── heatmaps/
│   ├── css/
│   │   └── style.css
│   ├── js/
│
├── templates/
│   ├── index.html
│   ├── result.html
│   ├── dashboard.html
│
├── utils/
│   ├── preprocessing.py
│   ├── predict.py
│   ├── gradcam.py
│   ├── report_logic.py
│
├── train.py
├── app.py
├── requirements.txt
└── README.md
```

Refer to project blueprint provided by the user for detailed functionality.

## About the Project
**OsteoAI** is an intelligent medical application designed to aid healthcare professionals in diagnosing and assessing bone density conditions from X-ray images. Utilizing state-of-the-art Deep Transfer Learning via the MobileNetV2 architecture, the application accurately classifies conditions into **Normal**, **Osteopenia**, or **Osteoporosis**. 

Beyond basic predictions, OsteoAI acts as an Explainable AI (XAI) tool, employing Grad-CAM heatmaps to visually isolate and highlight the precise bone regions influencing its diagnostic decisions. This ensures medical transparency and builds trust in AI-assisted diagnoses. The application also provides an integrated dashboard for visualizing training metrics and automatically generates printable, personalized medical reports based on multi-parameter patient data.

### 💡 30-Second Viva/Hackathon Pitch
*"Our OsteoAI system leverages deep transfer learning using MobileNetV2 to analyze X-ray images and classify them into Normal, Osteopenia, or Osteoporosis. The model was trained on a robust dataset of nearly 2,000 images, and we froze the base image-recognition layers while adding our own customized dense classification layers to output probabilities.*

*What makes our approach stand out is explainability—we integrated Grad-CAM heatmaps so that doctors aren’t just getting a blind diagnosis; they can visually see exactly which regions of the bone density influenced the AI's prediction. The model ultimately achieved a balanced 70%+ test accuracy, preventing overfitting through dynamic early stopping."*

## Model Training

The OsteoAI model was trained using a **deep learning transfer learning approach** to classify bone X-ray images into three categories:

- **Normal**
- **Osteopenia**
- **Osteoporosis**

Transfer learning was used to leverage pre-trained knowledge from large image datasets and adapt it for medical image classification.

### Dataset Preparation

The dataset consisted of labeled **bone X-ray images** categorized into three classes.

#### Dataset Split

| Dataset | Images |
| ----------- | ----------- |
| Training Set | 1,361 |
| Validation Set | 293 |
| Test Set | 293 |
| Total Images | 1,947 |

Split ratio:

**70% Training**
**15% Validation**
**15% Testing**

This split ensures the model learns patterns while being evaluated on unseen data.

### Image Preprocessing

Before training, images were preprocessed to ensure consistency and better model performance.

Steps included:

- Resizing images to **224 × 224 pixels**
- Converting to **RGB format**
- Pixel value **normalization**
- Data augmentation to improve generalization

Typical augmentations include:
- Rotation
- Horizontal flipping
- Zoom
- Brightness adjustments

These steps help the model **avoid overfitting and learn robust features**.

### Model Architecture

The model is based on **MobileNetV2**, a lightweight convolutional neural network pre-trained on the **ImageNet dataset**.

#### Base Model

MobileNetV2 (pre-trained)

The base layers were **frozen** during initial training to preserve learned features.

#### Custom Classification Layers

Added layers:

Dense Layer (128 neurons, ReLU)

Dropout Layer (0.5)  
Prevents overfitting

Output Layer

Dense (3 neurons, Softmax)

This layer outputs probabilities for:
- Normal
- Osteopenia
- Osteoporosis

### Training Configuration

| Parameter | Value |
| ----------- | ----------- |
| Optimizer | Adam |
| Learning Rate | 0.0001 |
| Loss Function | Categorical Crossentropy|
| Batch Size | 16 |
| Epochs | 11 |
| Early Stopping | Enabled |

Early stopping was used to **monitor validation loss** and stop training when the model stopped improvements.

This prevents **overfitting**.

### Training Progress

During training:

- Training accuracy gradually increased
- Validation accuracy stabilized around **72%**
- Training loss steadily decreased
- Validation loss remained stable after convergence

The best model was obtained at **epoch 11**.

### Model Performance

Test dataset results:

Accuracy: **70%**

Class-wise F1-score: **0.70**

This shows balanced performance across all three classes.

### Explainability

To improve trust in predictions, **Grad-CAM heatmaps** were used.

These highlight the **regions of the X-ray image influencing the AI prediction**.

This allows doctors or users to visually understand **why the model made a specific prediction**.

### Training Outcome

The trained model can successfully:

✔ Analyze bone X-ray images
✔ Detect bone density conditions
✔ Classify into Normal, Osteopenia, or Osteoporosis
✔ Provide explainable AI results

### Future Training Improvements

To improve performance further:

- Increase dataset size
- Use advanced architectures like **EfficientNet or DenseNet**
- Apply **fine-tuning of deeper layers**
- Implement **class balancing techniques**