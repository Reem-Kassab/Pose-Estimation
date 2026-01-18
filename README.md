# ✋ Sign Language Recognition using Pose Estimation

## 📝 Description
This project implements a real-time **Sign Language Recognition** system aimed at bridging the communication gap for the deaf and hard-of-hearing community. 

Instead of relying on heavy deep learning models using raw images, this system utilizes **Pose Estimation** technology. It extracts hand and body landmarks (keypoints) from video input to create a structured dataset (CSV). These coordinates are then fed into a machine learning classifier to accurately predict Sign Language letters in real-time.

## 🚀 Key Features
* **Custom Dataset:** Built from scratch by recording specific gesture samples for Sign Language letters.
* **Efficient Processing:** Uses landmark coordinates (Skeleton) rather than full images, making the model extremely fast and lightweight.
* **Real-Time Detection:** Capable of instantly translating gestures to text via webcam.
* **Robust Classification:** Trained using Machine Learning algorithms for high accuracy.

## 🛠️ Technologies Used
* **Pose Estimation:** MediaPipe (Google)
* **Computer Vision:** OpenCV
* **Machine Learning:** Scikit-Learn (Random Forest / SVM)
* **Data Processing:** NumPy, Pandas

## 💻 How it Works
1.  **Data Collection:** Captured video sequences for each target letter.
2.  **Feature Extraction:** Processed videos to extract hand landmarks (x, y, z coordinates) and saved them to a CSV file.
3.  **Training:** Trained a classifier on the CSV data to distinguish between different hand configurations.
4.  **Inference:** The live webcam feed is processed to extract landmarks, which are passed to the model for instant prediction.

## 🏃‍♀️ How to Run
1.  Clone the repository.
2.  Install dependencies:
    ```bash
    pip install opencv-python mediapipe scikit-learn pandas numpy
    ```
3.  Run the real-time detection script:
    ```bash
    python realtime.ipynb
    ```
