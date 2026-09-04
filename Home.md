Welcome to the REAL-TIME-AI-GENERATED-MEDIA-DETECTION-SYSTEM-USING-CYBERSECURITY wiki!
Real-Time AI-Generated Media Detection System

Welcome to the official Wiki documentation for the **Real-Time AI-Generated Media Detection System**.

📌 Project Overview
This project is a multi-modal media authenticity verification system designed to detect deepfakes across images, videos, and audio streams within a single unified web platform.

🛠️ Tech Stack
Language:Python 3.x
Frontend:Streamlit
Deep Learning:PyTorch (ResNet-18)
Media Processing:OpenCV (Video keyframe sampling), Librosa (Audio spectral analysis), PIL (Image normalization)
Database:PostgreSQL (`DS_detection_db`)

🧱 Core Modules
1. `ui_dashboard.py` — Streamlit front-end user interface and file uploader.
2. `media_processor.py` — Data preprocessing for images, videos, and audio files.
3. `ai_detector.py` — Deep learning inference engine running the ResNet-18 model (`deepfake_resnet18.pth`).
4. `result_engine.py` — Aggregates prediction scores, applies thresholding, and logs audit trails into PostgreSQL.

🚀 How to Run Locally
1. Clone the repository:
   ```bash
   git clone [https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git](https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git)
   cd YOUR_REPOSITORY_NAME

1.Install Dependencies:

pip install -r requirements.txt

2.Launch the web application:

streamlit run ui_dashboard.py

