# 🔢 CNN Handwritten Digit Classifier

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Deep Learning](https://img.shields.io/badge/Deep_Learning-TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)
![Computer Vision](https://img.shields.io/badge/Computer_Vision-CNN-673AB7?style=flat-square)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Pillow](https://img.shields.io/badge/Image_Processing-Pillow-00897B?style=flat-square)
![Streamlit](https://img.shields.io/badge/Streamlit-Web_App-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

## 🌐 Live Application

![Streamlit](https://cnnhandwrittendigitclassifier-j4fmppohhawkzpdbtv37hk.streamlit.app/)

Explore handwritten digit recognition using Deep Learning, Computer Vision, and an interactive Streamlit application.

The application can currently be launched locally using the installation instructions provided below.

A public deployment URL has not yet been documented.

---

## 📌 Project Overview

**CNN Handwritten Digit Classifier** is a Deep Learning-powered image classification application designed to recognize handwritten digits from 0 to 9 using a Convolutional Neural Network (CNN).

The application accepts handwritten digit images, performs structured image preprocessing, and generates classification predictions using a pre-trained TensorFlow Keras model.

The project demonstrates the practical integration of Deep Learning, Computer Vision, numerical data processing, and interactive web application development.

### Project Highlights

| Category | Description |
|---|---|
| Project Domain | Artificial Intelligence |
| Specialization | Deep Learning and Computer Vision |
| Problem Type | Multiclass Image Classification |
| Model Type | Convolutional Neural Network |
| Input | Handwritten digit image |
| Output | Predicted digit and confidence score |
| Application Framework | Streamlit |
| Model Format | Keras (.keras) |

---

## 🏢 Business Problem and Solution

### Business Problem

Organizations frequently process handwritten numerical information in documents, forms, educational records, and financial records.

Manual interpretation and data entry can introduce challenges such as:

- Time-consuming manual processing.
- Human errors during data entry.
- Increased operational effort.
- Difficulty automating handwritten information processing.
- Inconsistent interpretation of handwritten digits.

### Proposed Solution

This project demonstrates an automated handwritten digit classification system using Deep Learning.

The application converts handwritten images into numerical representations and processes them through a trained CNN model to identify the corresponding digit.

### Potential Business Applications

| Industry | Potential Application |
|---|---|
| Banking | Handwritten numerical information recognition |
| Education | Handwritten answer digitization |
| Logistics | Postal code recognition |
| Administration | Automated form processing |
| Document Management | Numerical record digitization |
| OCR Systems | Handwritten digit recognition modules |

These are potential application areas rather than implemented enterprise integrations.

---

## 🎯 Project Objectives

- Understand Deep Learning fundamentals.
- Explore Convolutional Neural Networks.
- Implement image preprocessing techniques.
- Convert image data into numerical arrays.
- Integrate a pre-trained classification model.
- Perform multiclass image classification.
- Generate prediction confidence scores.
- Develop an interactive Streamlit application.
- Demonstrate end-to-end model inference.

---

## 🚀 Key Features

- **Handwritten Digit Recognition:** Classifies individual digits from 0 to 9.
- **Image Upload:** Supports PNG, JPG, and JPEG files.
- **Image Preview:** Displays the uploaded grayscale image.
- **Grayscale Conversion:** Converts images into single-channel representations.
- **Image Resizing:** Resizes images to 28 × 28 pixels.
- **Pixel Inversion:** Processes dark handwriting on light backgrounds.
- **Image Normalization:** Scales pixel values between 0 and 1.
- **CNN Model Integration:** Loads a saved TensorFlow Keras model.
- **Digit Prediction:** Identifies the class with the highest model output.
- **Confidence Score:** Displays prediction confidence as a percentage.
- **Interactive Interface:** Provides a Streamlit-based web application.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| TensorFlow | Deep Learning framework |
| Keras | Model loading and inference |
| CNN | Handwritten digit classification |
| NumPy | Numerical computation and array processing |
| Pillow (PIL) | Image loading and preprocessing |
| Streamlit | Interactive web application |
| GitHub | Source code hosting |

### Python Dependencies

The project uses the following dependencies defined in `requirements.txt`:

```text
streamlit
tensorflow
numpy
pillow
```

---

## ⚙️ Project Workflow

### End-to-End System Architecture

```mermaid
flowchart TD

    A["👤 User"] --> B["🌐 Streamlit Application"]
    B --> C["📤 Upload Handwritten Image"]
    C --> D["🖼️ Grayscale Conversion"]
    D --> E["📐 Resize to 28 × 28"]
    E --> F["🔢 NumPy Array Conversion"]
    F --> G["🔄 Pixel Inversion"]
    G --> H["📊 Pixel Normalization"]
    H --> I["📦 Reshape Input Array"]
    I --> J["🧠 Pre-trained CNN Model"]
    J --> K["🎯 Digit Prediction"]
    K --> L["📈 Confidence Score"]
    L --> M["✅ Display Classification Result"]

    classDef user fill:#1565C0,stroke:#0D47A1,color:#FFFFFF
    classDef application fill:#FF4B4B,stroke:#C62828,color:#FFFFFF
    classDef input fill:#00838F,stroke:#006064,color:#FFFFFF
    classDef preprocessing fill:#EF6C00,stroke:#E65100,color:#FFFFFF
    classDef model fill:#673AB7,stroke:#4527A0,color:#FFFFFF
    classDef prediction fill:#2E7D32,stroke:#1B5E20,color:#FFFFFF

    class A user
    class B application
    class C input
    class D,E,F,G,H,I preprocessing
    class J model
    class K,L,M prediction
```

### Workflow Explanation

| Step | Process | Description |
|---|---|---|
| 1 | Image Upload | User uploads a handwritten digit image |
| 2 | Grayscale Conversion | Converts the image into a single channel |
| 3 | Image Resizing | Resizes the image to 28 × 28 pixels |
| 4 | Array Conversion | Converts the image into a NumPy array |
| 5 | Pixel Inversion | Inverts pixel intensity values |
| 6 | Normalization | Scales pixel values between 0 and 1 |
| 7 | Reshaping | Prepares the CNN input dimensions |
| 8 | Model Inference | Processes the image using the saved model |
| 9 | Classification | Identifies the predicted digit |
| 10 | Result Display | Displays prediction and confidence |

---

## 🧠 Dataset and Model

### Dataset Context

The application is designed for MNIST-style handwritten digit recognition.

MNIST is a commonly used benchmark for handwritten digit classification involving grayscale images and ten digit classes.

However, the repository does not contain the original training dataset, training notebook, or dataset preparation script.

Therefore, the exact dataset used to train the saved model and its training-test split are not independently established.

### Model Configuration

| Model Attribute | Description |
|---|---|
| Model Type | Convolutional Neural Network |
| Model Framework | TensorFlow Keras |
| Model File | mnist_cnn.keras |
| Model Format | .keras |
| Classification Type | Multiclass Classification |
| Expected Image Dimensions | 28 × 28 pixels |
| Image Channels | 1 – Grayscale |
| Input Array Shape | (1, 28, 28, 1) |
| Target Digit Range | 0–9 |
| Prediction Method | Model inference |
| Confidence Calculation | Maximum model output × 100 |

### Convolutional Neural Network

A Convolutional Neural Network is a Deep Learning architecture commonly used to recognize visual patterns and spatial features in images.

CNNs are suitable for handwritten digit recognition because they can learn patterns such as edges, curves, shapes, and pixel relationships.

### Conceptual CNN Architecture

```mermaid
flowchart LR

    A["Input Image"] --> B["Feature Extraction"]
    B --> C["Feature Processing"]
    C --> D["Classification"]
    D --> E["Predicted Digit"]

    classDef input fill:#1565C0,stroke:#0D47A1,color:#FFFFFF
    classDef feature fill:#EF6C00,stroke:#E65100,color:#FFFFFF
    classDef model fill:#673AB7,stroke:#4527A0,color:#FFFFFF
    classDef output fill:#2E7D32,stroke:#1B5E20,color:#FFFFFF

    class A input
    class B,C feature
    class D model
    class E output
```

This diagram represents the conceptual CNN classification process. The exact internal layers of the saved model have not been independently inspected.

### Image Preprocessing

Before performing classification, the application prepares the uploaded image using the following operations:

| Technique | Purpose |
|---|---|
| Grayscale Conversion | Reduces the image to one channel |
| Resizing | Matches the expected image dimensions |
| NumPy Conversion | Represents pixels numerically |
| Pixel Inversion | Converts dark handwriting into light foreground pixels |
| Normalization | Scales pixel intensity values |
| Reshaping | Adds batch and channel dimensions |

### Input Shape Explanation

```text
(1, 28, 28, 1)

1  → Batch size
28 → Image height
28 → Image width
1  → Grayscale channel
```

### Model Loading

The saved model is loaded using TensorFlow Keras.

```python
model = tf.keras.models.load_model("mnist_cnn.keras")
```

This allows the application to perform predictions without retraining the model.

---

## 📂 Project Structure

```text
CNN_Handwritten_Digit_Classifier/
│
├── app.py
├── mnist_cnn.keras
├── requirements.txt
└── README.md
```

| File | Description |
|---|---|
| app.py | Streamlit application, preprocessing, and prediction logic |
| mnist_cnn.keras | Saved CNN classification model |
| requirements.txt | Required Python dependencies |
| README.md | Project documentation |

---

## 💻 Installation and Setup

### Prerequisites

- Python
- pip package manager
- Git
- Web browser

Use a Python version compatible with the installed TensorFlow release.

### Step 1 — Clone the Repository

```bash
git clone https://github.com/pravina6/CNN_Handwritten_Digit_Classifier.git
```

### Step 2 — Navigate to the Project Directory

```bash
cd CNN_Handwritten_Digit_Classifier
```

### Step 3 — Create a Virtual Environment

```bash
python -m venv venv
```

### Step 4 — Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### Step 5 — Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 6 — Run the Application

```bash
streamlit run app.py
```

### Step 7 — Open the Application

```text
http://localhost:8501
```

---

## 🧪 Sample Input and Output

### How to Use the Application

1. Launch the Streamlit application.
2. Prepare an image containing a single handwritten digit.
3. Use dark handwriting on a light background.
4. Upload the image in PNG, JPG, or JPEG format.
5. The application automatically preprocesses the image.
6. View the predicted digit and confidence score.

### Sample Classification Scenarios

| Sample Input | Expected Output |
|---|---|
| Handwritten digit 0 | 0 |
| Handwritten digit 2 | 2 |
| Handwritten digit 5 | 5 |
| Handwritten digit 7 | 7 |
| Handwritten digit 9 | 9 |

These are illustrative examples of the intended classification behavior, not recorded test results.

### Example — Correct Classification

![Result](https://img.shields.io/badge/Classification-Correct-2E7D32?style=for-the-badge)
![Prediction](https://img.shields.io/badge/Predicted_Digit-7-2E7D32?style=flat-square)

| Attribute | Example |
|---|---|
| Actual Digit | 7 |
| Predicted Digit | 7 |
| Classification | Correct |

### Example — Incorrect Classification

![Result](https://img.shields.io/badge/Classification-Incorrect-D32F2F?style=for-the-badge)
![Prediction](https://img.shields.io/badge/Predicted_Digit-3-D32F2F?style=flat-square)

| Attribute | Example |
|---|---|
| Actual Digit | 8 |
| Predicted Digit | 3 |
| Classification | Incorrect |

The correct and incorrect classification badges are illustrative documentation examples. The current application does not automatically compare predictions against ground-truth labels.

---

## 📊 Model Performance

The application generates a predicted digit and confidence score using the saved CNN model.

### Prediction Confidence

The confidence score is calculated using the maximum value returned by the model.

```python
prediction = model.predict(image_array)

predicted_digit = np.argmax(prediction)

confidence = np.max(prediction) * 100
```

Prediction confidence represents the model's output for an individual image. It should not be interpreted as overall model accuracy.

### Recommended Evaluation Metrics

| Evaluation Metric | Purpose | Status |
|---|---|---|
| Accuracy | Measures overall prediction correctness | Not documented |
| Precision | Measures correctness of class predictions | Not documented |
| Recall | Measures identification of actual class instances | Not documented |
| F1-Score | Balances precision and recall | Not documented |
| Confusion Matrix | Identifies classification errors | Not documented |
| Training Loss | Measures error during training | Not documented |
| Validation Loss | Measures error on validation data | Not documented |

No numerical performance claims are included because verified evaluation results are not available in the repository.

### Current Limitations

- Supports individual handwritten digit images.
- Does not currently support multiple-digit recognition.
- Does not currently support handwritten alphabet recognition.
- Preprocessing assumes dark handwriting on a light background.
- Prediction quality may depend on image quality and handwriting style.
- Confidence scores do not guarantee prediction correctness.
- Training and evaluation results are not documented.

---

## ☁️ Streamlit Deployment

The application can be deployed using Streamlit Community Cloud.

### Deployment Architecture

```mermaid
flowchart LR

    A["Python Source Code"] --> B["GitHub Repository"]
    B --> C["Streamlit Cloud"]
    C --> D["Web Application"]
    D --> E["End User"]

    classDef source fill:#3776AB,stroke:#1A5276,color:#FFFFFF
    classDef github fill:#24292E,stroke:#000000,color:#FFFFFF
    classDef streamlit fill:#FF4B4B,stroke:#C62828,color:#FFFFFF
    classDef output fill:#2E7D32,stroke:#1B5E20,color:#FFFFFF

    class A source
    class B github
    class C,D streamlit
    class E output
```

### Deployment Configuration

| Configuration | Value |
|---|---|
| Hosting Platform | Streamlit Community Cloud |
| Repository | CNN_Handwritten_Digit_Classifier |
| Repository Owner | pravina6 |
| Branch | main |
| Main Application File | app.py |
| Model File | mnist_cnn.keras |
| Dependencies | requirements.txt |

### Deployment Steps

1. Visit [Streamlit Community Cloud](https://share.streamlit.io/).
2. Sign in using your GitHub account.
3. Select the project repository.
4. Select the `main` branch.
5. Configure `app.py` as the main application file.
6. Deploy the application.
7. Add the generated public application URL to this README.

---

## 🔮 Future Enhancements

- Add a real-time handwritten digit drawing canvas.
- Support multiple-digit recognition.
- Implement automatic digit cropping and centering.
- Improve image preprocessing.
- Implement automatic background detection.
- Visualize class prediction probabilities.
- Add a model evaluation dashboard.
- Generate a confusion matrix.
- Document model training and validation results.
- Extend classification to handwritten alphabets.
- Integrate Explainable AI using Grad-CAM.
- Develop REST API endpoints using FastAPI.
- Explore integration with OCR systems.
- Deploy the application publicly.

---

## 🎓 Learning Outcomes

This project demonstrates practical skills across Artificial Intelligence, Deep Learning, Computer Vision, and application development.

### Programming

- Python Programming
- NumPy Array Operations
- Numerical Data Processing
- Python Dependency Management

### Deep Learning

- Convolutional Neural Networks
- Multiclass Classification
- TensorFlow and Keras
- Pre-trained Model Integration
- Model Inference
- Prediction Confidence

### Computer Vision

- Image Classification
- Image Preprocessing
- Grayscale Conversion
- Image Resizing
- Pixel Inversion
- Image Normalization
- Image Array Reshaping

### Application Development

- Streamlit Web Application Development
- Image Upload and Preview
- Deep Learning Model Integration
- Interactive Result Visualization
- GitHub Repository Management
- Cloud Deployment Preparation

### Technical Skills Summary

![Python](https://img.shields.io/badge/Programming-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![AI](https://img.shields.io/badge/Artificial_Intelligence-Deep_Learning-673AB7?style=flat-square)
![TensorFlow](https://img.shields.io/badge/Framework-TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![CNN](https://img.shields.io/badge/Neural_Network-CNN-8E24AA?style=flat-square)
![CV](https://img.shields.io/badge/Computer_Vision-Image_Classification-1565C0?style=flat-square)
![Streamlit](https://img.shields.io/badge/Application-Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

---

## 🔗 GitHub Repository

[![GitHub Repository](https://img.shields.io/badge/GitHub-View_Repository-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/pravina6/CNN_Handwritten_Digit_Classifier)

**Repository:** [CNN Handwritten Digit Classifier](https://github.com/pravina6/CNN_Handwritten_Digit_Classifier)

**GitHub Profile:** [pravina6](https://github.com/pravina6)

---

⭐ If you find this project useful, consider giving the repository a star.

**Deep Learning | Computer Vision | Artificial Intelligence | Python | TensorFlow | CNN | Streamlit**

*Transforming handwritten images into intelligent digital predictions through Deep Learning and Computer Vision.*
