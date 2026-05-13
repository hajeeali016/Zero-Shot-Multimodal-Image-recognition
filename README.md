# Zero-Shot Multimodal Image Recognition System

This project, titled **"Zero Shot Multimodal Image Recognition Using ESRGAN and Vision Language Models via CLIP,"** was developed as a Bachelor of Technology project in Computer Science and Engineering (Artificial Intelligence) at **Pragati Engineering College**.

---

## 🚀 Project Overview
Traditional image classification models rely heavily on large, expensive annotated datasets and often struggle with unseen categories. This project introduces a **zero-shot multimodal framework** that eliminates the need for labeled training data for every new category.

By integrating **ESRGAN** for image quality enhancement and **CLIP** for vision-language understanding, the system can accurately recognize objects in low-resolution images by comparing visual features with natural language descriptions.

## 🛠️ Key Features
* **Zero-Shot Learning:** Recognize objects never seen during training using semantic relationships between images and text.
* **Image Enhancement:** Uses **ESRGAN** (Enhanced Super-Resolution Generative Adversarial Network) to restore fine details and improve the resolution of blurry or low-quality inputs.
* **Multimodal Alignment:** Leverages **CLIP** (Contrastive Language-Image Pretraining) to map visual and textual embeddings into a shared semantic space for similarity matching.
* **Explainable AI (XAI):** Generates heatmaps to highlight the specific regions of an image that influenced the model's prediction.
* **Interactive Dashboard:** A Flask-based web interface for seamless image uploading and real-time analysis visualization.

## 💻 Technical Stack
* **Language:** Python
* **Deep Learning Framework:** PyTorch
* **Web Framework:** Flask
* **Computer Vision:** OpenCV, NumPy, ESRGAN, CLIP
* **Frontend:** HTML, CSS, JavaScript, Bootstrap

## 📁 Core Modules
1. **Image Preprocessing:** Cleans, resizes, and normalizes input data.
2. **Super-Resolution (ESRGAN):** Upscales and sharpens low-quality images.
3. **Feature Extraction (CLIP):** Converts visual content into high-dimensional math vectors (embeddings).
4. **Similarity Matcher:** Calculates the cosine similarity between image vectors and textual labels to find the best match.
5. **XAI Module:** Provides transparency through heatmaps and confidence scoring.

## 📊 Performance Evaluation
The system is evaluated using the following metrics to ensure reliability:
* **Accuracy:** Overall correctness of classifications.
* **Precision & Recall:** Effectiveness in handling correct categories and minimizing missed detections.
* **Cosine Similarity:** Measures how closely image features align with the semantic meaning of text.

---

## 👥 Project Contributors
* **Saladi Durga Prasanna**
* **Aeirapu Reshma**
* **Pullela Jagruthi**
* **Md Hajee Ali**
* **Vathadi Sri Ram**

**Supervised by:** Mrs. K. Lakshmi Viveka, M. Tech. (Ph.D), Associate Professor & HOD.
