# 🧠 Cognitive Mirror
### Multimodal AI-Based Emotion Analysis and Facial Generation System

Cognitive Mirror is an AI-powered multimodal platform that combines Deep Learning, Computer Vision, Natural Language Processing, and Generative AI to analyze emotions from text, facial images, voice, and video.

The project integrates multiple AI models into a unified Gradio-based interface, providing emotion analysis, facial reconstruction, emotion-based face generation, face morphing, and enhancement.

## ✨ Features

- **Text Emotion Analysis:** Detects 28 emotion categories using DistilBERT.
- **Facial Emotion Recognition:** Recognizes seven facial expressions using ResNet18 trained on RAF-DB.
- **Autoencoder (AE):** Facial image reconstruction and noise removal.
- **Variational Autoencoder (VAE):** Latent-space learning and image reconstruction.
- **GAN Face Generation:** Generates synthetic facial images using DCGAN and Conditional GAN.
- **Face Morphing:** Transforms one face into another using facial landmarks and image blending.
- **Face Enhancement:** Improves facial image quality using facial restoration techniques.
- **Voice Emotion Analysis:** Detects emotions from speech using Wav2Vec2.
- **Speech Recognition:** Converts speech into text using Whisper.
- **Video Emotion Analysis:** Detects faces and analyzes facial expressions from video.
- **Multimodal Integration:** Connects different AI models for combined emotion analysis.

## 🧠 Models Used

| Model | Purpose |
|---|---|
| DistilBERT | Text emotion classification |
| CNN Autoencoder | Image reconstruction |
| Variational Autoencoder | Latent-space learning |
| DCGAN | Facial image generation |
| Conditional GAN | Emotion-based face generation |
| ResNet18 | Facial emotion recognition |
| Wav2Vec2 | Voice emotion recognition |
| Whisper | Speech transcription |
| SDXL-Turbo | Experimental image generation |

## 📊 Datasets

- **RAF-DB:** Real-world facial expression dataset containing seven emotion categories.
- **CelebA:** Facial image dataset used for GAN-based face generation.
- **Text Emotion Data:** Used for 28-category multi-label emotion classification.
- **Audio Samples:** Used for speech emotion analysis.

## 🛠️ Tech Stack

- **Language:** Python
- **Deep Learning:** PyTorch
- **NLP:** Hugging Face Transformers
- **Computer Vision:** OpenCV, MediaPipe
- **Generative AI:** GAN, DCGAN, cGAN, VAE
- **Audio Processing:** Wav2Vec2, Whisper
- **GUI:** Gradio
- **Development:** Google Colab
- **Storage:** Google Drive

## 🏗️ Project Architecture

```text
Cognitive Mirror
│
├── Transformer
│   └── Text Emotion Analysis
│
├── Image Processing
│   ├── Autoencoder
│   ├── Variational Autoencoder
│   └── Facial Emotion Recognition
│
├── GAN
│   ├── DCGAN
│   └── Conditional GAN
│
├── Face Lab
│   ├── Emotion Face Generation
│   ├── Face Morphing
│   └── Face Enhancement
│
├── Voice Analysis
│   ├── Wav2Vec2
│   └── Whisper
│
├── Video Analysis
│   └── Face Detection and Emotion Recognition
│
├── Multimodal Integration
│   └── Model Connectors and Fusion
│
└── Master GUI
    └── Gradio Interface
```

## 🚀 Getting Started

### Requirements

- Python
- PyTorch
- Gradio
- OpenCV
- Transformers
- NumPy
- Pillow
- MediaPipe

### Installation

```bash
git clone YOUR_REPOSITORY_URL
cd Cognitive-Mirror
pip install -r requirements.txt
```

### Run the Application

```bash
python app.py
```

Make sure the trained model checkpoints and configuration paths are available before launching the application.

*Note: Replace the repository URL and application filename with the actual values used in the final GitHub repository.*

## 📈 Project Highlights

- Multiple deep learning architectures integrated into one platform.
- Seven-category facial expression recognition.
- 28-category text emotion classification.
- Facial image reconstruction and generation.
- Emotion-conditioned face generation.
- Audio, video, and text-based emotion analysis.
- Interactive graphical user interface.

## 🔮 Future Scope

- Improved facial generation quality.
- More accurate emotion recognition.
- Real-time video emotion analysis.
- Improved multimodal fusion.
- Better facial enhancement.
- Downloadable analysis reports.
- Optimized model deployment.

## ⚠️ Disclaimer

Cognitive Mirror is developed for educational and research purposes. Emotion predictions are model-based estimates and should not be treated as definitive judgments of a person's emotional or psychological state.

## 👨‍💻 Project Information

**Project:** Cognitive Mirror  
**Domain:** Artificial Intelligence and Machine Learning  
**Focus:** Multimodal Emotion Recognition and Generative AI  
**Interface:** Gradio  
**Language:** Python

---

<img width="959" height="535" alt="Screenshot 2026-12-09 074808" src="https://github.com/user-attachments/assets/5d8c61b5-e426-404c-a023-b11e066a584d" />

<img width="953" height="517" alt="Screenshot 2026-12-09 074736" src="https://github.com/user-attachments/assets/e9b76821-f31d-45b9-8655-64bb735b0a59" />

<img width="959" height="506" alt="Screenshot 2026-12-09 074907" src="https://github.com/user-attachments/assets/01356f4e-298c-4f18-90f5-4c3f0e20fcea" />

<img width="374" height="103" alt="Screenshot 2026-12-08 232617" src="https://github.com/user-attachments/assets/b089bff5-733d-40de-b167-2ba3c69cc7b2" />
