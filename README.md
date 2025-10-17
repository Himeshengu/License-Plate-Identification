# 🚗 Automatic License Plate Recognition Using YOLOv8 and EfficientNet B7  

📄 **Published Paper:** [IEEE Xplore - ICCCIS 2023](https://ieeexplore.ieee.org/document/10425775)  

> A two-phase ALPR framework utilizing YOLOv8 for efficient license plate detection and EfficientNet B7 for accurate character recognition.  

---

## 🧠 Overview  

This repository presents an **Automatic License Plate Recognition System (ALPRS)** designed for real-time and precise vehicle identification. The system integrates:  

- 🔍 **YOLOv8** – to detect license plates within vehicle images.  
- 🔤 **EfficientNet B7** – to accurately recognize the alphanumeric characters on the plates.  

The approach effectively handles challenges such as lighting inconsistencies and complex environments using modern deep learning models.  

---

## 👨‍💻 Authors  

- **Himesh Engu**  
- **Rohan Reddy B**  
- **Gunti Swathi**  

🎤 *Presented at the 4th International Conference on Computing Communication and Intelligent Systems (ICCCIS-2023), held on November 3–4, 2023.*  

---

## 🚦 Problem Statement  

Manual vehicle identification methods are inefficient and prone to human error. Many existing ALPR systems struggle in uncontrolled, real-world conditions. This project aims to:  
- Enhance accuracy in diverse environments.  
- Deliver high-speed recognition suitable for traffic monitoring and surveillance.  

---

## 💡 Proposed Solution  

A **two-phase deep learning-based ALPR system** was developed:  

### 1. License Plate Detection  
Using **YOLOv8**, a cutting-edge object detection model that features:  
- Anchor-free detection  
- Lightweight structure  
- Improved loss computation  
- Spatial pyramid pooling for better context understanding  

### 2. Character Recognition  
Employing **EfficientNet B7**, a high-accuracy CNN pretrained on ImageNet, providing:  
- Excellent recognition accuracy  
- Reduced computational complexity  
- Strong generalization to unseen plate formats  

---

## 🛠️ Methodology  

![System Architecture](images/img3.jpg)  

### 🔲 Stage 1: YOLOv8 for License Plate Detection  
- Model trained to detect two classes: plate and background  
- Workflow includes:
  - Grid-based localization  
  - Non-Maximum Suppression (NMS)  
  - Output refinement  

### 🔡 Stage 2: EfficientNet B7 for Character Recognition  
- Multiple CNNs were tested — EfficientNet B7 achieved the top accuracy of **98.22%**.  

---

## 📊 Datasets  

![Dataset](images/img2.jpg)  

| Dataset | Description |
|----------|--------------|
| **Artificial Mercosur** | 3,840 license plate images from 5 South American countries |
| **Open-source OCR** | 37,623 character samples (0–9, A–Z) |
| **Custom Test Set** | 500 annotated real-world vehicle images |

---

## 📈 Results & Analysis  

### 🔍 Detection Performance  
YOLOv8 delivered superior precision and recall compared to traditional detectors.  

![Detection](images/img6.jpg)  

### 🔡 Character Recognition Performance  
EfficientNet B7 achieved:  
- **98.22% character-level accuracy**  
- Excellent adaptability to varied license plate designs  

![Character Bar Chart](images/img4.jpg)  
![Character Bar Chart](images/img5.jpg)  

---

## 🧪 Real-World Testing  

### Example on Camera-Captured Image  
![Sample Result](images/img7.jpg)  

### Evaluation on Custom Dataset  
![Overall Result](images/img8.jpg)  

---

## 🧾 Conclusion  

By combining **YOLOv8** for detection and **EfficientNet B7** for recognition, this ALPR system achieves outstanding accuracy and speed.  
It is optimized for real-world deployment, performing reliably across lighting and environmental variations.  

---

## 🔭 Future Enhancements  

- Improve performance in adverse weather and lighting conditions  
- Expand dataset coverage for global plate formats  
- Optimize real-time inference for edge or embedded devices  

---

## 🙏 Acknowledgements  

Special thanks to **ICCCIS 2023** for providing a platform to present our work, and to the open-source community for resources that supported this research.  

---

## 🤝 Contribution  

Contributions and collaborations are welcome! You can:  
- Submit a pull request  
- Report issues  
- Reach out directly for collaboration  

---

## 📬 Contact  

For inquiries or collaborations:  

**Himesh Engu**  
📧 [enguhimesh01@gmail.com](mailto:enguhimesh01@gmail.com)  

---

## 📄 License  

This project is released under the **MIT License**. Refer to the [LICENSE](LICENSE) file for more details.  

---

⭐ *If this project helped you, please consider giving it a star!*  
