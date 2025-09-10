# Depth Estimation from Low-Light RGB Images  

## 📌 Project Overview  
This project focuses on **predicting depth maps from real-world low-light RGB images**. The task is challenging due to the presence of intentional degradations such as noise, blur, and reduced illumination.  

A deep learning model was developed to generate reliable depth estimates despite these degradations, enabling applications in **autonomous navigation, robotics, AR/VR, and low-light computer vision systems**.  

---

## ⚙️ Features    
- Deep CNN-based model following the UNET architecture for depth estimation.  
- Robustness to noise, blur, and illumination variations.  
- Evaluation using **Root Mean Squared Error (RMSE)**.

---

## 📊 Dataset  
- **Img Dir:** RGB images captured in low-light or degraded settings.  
- **Depth Dir:** Ground-truth depth maps.

---

## 📌 Results
- The trained model successfully generates **smooth and accurate depth maps** even under severe low-light degradations.
- Performance is benchmarked against **RMSE**.
- Achieved RMSE of **17.55663** and **3rd Rank** in the contest.

---