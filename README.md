
# 🫁 Pneumonia Detection from Chest X-ray

A deep learning web app that detects **Pneumonia** from chest X-ray images using a fine-tuned ResNet18 model.

This project demonstrates an end-to-end machine learning pipeline:
- Data loading
- Model training
- Evaluation
- Deployment using Streamlit

---

## 🚀 Features

- Upload chest X-ray images
- Predicts **Normal** or **Pneumonia**
- Real-time inference
- Simple and clean UI using Streamlit

---

## 🧠 Model Details

- **Model:** ResNet18 (pretrained on ImageNet)
- **Technique:** Transfer Learning
- **Modification:** Final layer modified for 2 classes
- **Loss Function:** CrossEntropyLoss
- **Optimizer:** Adam

---

## 📊 Performance

| Metric | Value |
|--------|------|
| Accuracy | ~95% |
| Pneumonia Recall | ~96% |
| False Negatives | 32 |

> ⚠️ In medical AI, minimizing false negatives is critical.  
> This model achieves ~96% recall on Pneumonia cases, reducing missed diagnoses.

---

## ⚙️ Installation

```bash
# Clone the repository
git clone [https://github.com/SamarthDasre/pneumonia-detection.git](https://github.com/SamarthDasre/pneumonia-detection.git)

# Navigate to the directory
cd pneumonia-detection

# Install dependencies
pip install -r requirements.txt

# Run the app
streamlit run app.py     
```

---

## 📂 Project Structure

```text
pneumonia-detection/
│
├── app.py              # Streamlit Web App
├── src/                # Source code for model & processing
├── requirements.txt    # Dependencies
└── README.md           # Documentation
```

---

## 📁 Dataset
Chest X-ray dataset from Kaggle.
*(Dataset not included due to size limits)*

---

## ⚠️ Note
The model file (`.pth`) is not included in the repository due to size limits. You can train the model locally using the training scripts provided in the `src/` directory.

---

## 🚀 Future Improvements
- Further reduce false negatives for higher safety.
- Add confidence score output for each prediction.
- Improve model generalization across different X-ray machines.

---

## 👨‍💻 Author

**Samarth Dasre** Computer Science & Engineering Student  
Brahmdevdada Mane Institute of Technology (BMIT), Solapur
```
