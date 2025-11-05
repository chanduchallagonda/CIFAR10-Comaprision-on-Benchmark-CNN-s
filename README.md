# 🧠 Image Classification using CNN Architectures

This project compares **five popular Convolutional Neural Network (CNN) architectures** — **VGG11, ResNet18, GoogleNet, DenseNet, and EfficientNet** — for image classification using the **CIFAR-10** dataset.

---

## 📊 Dataset

**Dataset:** [CIFAR-10](https://www.cs.toronto.edu/~kriz/cifar.html)  
- 60,000 color images (32×32 px) across **10 classes** — airplane, car, bird, cat, deer, dog, frog, horse, ship, and truck.  
- 50,000 training and 10,000 testing samples.  
- A standard benchmark for evaluating image classification models. :contentReference[oaicite:0]{index=0}

---

## ⚙️ Implemented Architectures

- **VGG11** – Deep CNN with sequential convolution and fully connected layers.  
- **ResNet18** – Residual connections to solve vanishing gradient problems.  
- **GoogleNet (Inception)** – Parallel convolution branches to capture multiscale features.  
- **DenseNet** – Densely connected layers promoting feature reuse.  
- **EfficientNet** – Compound scaling for optimal balance between accuracy and efficiency. :contentReference[oaicite:1]{index=1}

Each model was trained using **PyTorch** with:
- **Adam optimizer**, **Cross-Entropy Loss**
- Techniques like **regularization**, **dropout**, and **early stopping** to reduce overfitting.

---

## 🧩 Results Summary


**DenseNet** achieved the highest accuracy, while **EfficientNet** showed strong efficiency and scalability. :contentReference[oaicite:2]{index=2}

---

## 🚀 Key Takeaways
- Regularization improved generalization for traditional CNNs.  
- **DenseNet** excelled at feature reuse and performance.  
- **EfficientNet** offered the best trade-off between accuracy and computational cost.  
- Proper selection of architecture and training strategy significantly impacts model efficiency.  

---

## 🧰 Tech Stack
- Python 3.10 +, PyTorch, NumPy, Pandas, Matplotlib  
- Trained and validated on CIFAR-10 dataset  

---

## 📈 Conclusion
The study highlights how architectural design choices influence model performance.  
**DenseNet** provides superior accuracy, while **EfficientNet** delivers efficient scalability, making it ideal for resource-constrained environments. :contentReference[oaicite:3]{index=3}
