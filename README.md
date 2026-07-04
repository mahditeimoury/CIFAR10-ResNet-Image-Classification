\# CIFAR-10 Image Classification using Custom ResNet



This repository contains a high-performance, custom-built ResNet architecture designed to classify images from the CIFAR-10 dataset. Through iterative optimization, fine-tuning regularization, and learning rate scheduling, the model achieves a stellar \*\*91%+ validation accuracy\*\*.



\---



\## 🚀 Features \& Optimization Journey



1\. \*\*Custom Residual Blocks:\*\* Implemented a tailored ResNet block with identity shortcuts and residual paths to eliminate the vanishing gradient problem.

2\. \*\*Data Augmentation:\*\* Integrated on-the-fly transformations (RandomFlip, RandomRotation, and RandomZoom) to make the model robust against overfitting.

3\. \*\*Advanced Learning Rate Scheduling:\*\* Leveraged ReduceLROnPlateau to dynamically drop the learning rate when validation loss stagnated, which drastically boosted final accuracy.

4\. \*\*Optimized Regularization:\*\* Replaced intrusive intermediate dropouts within convolutional blocks with structured L2 weight decay and a unified terminal dropout layer, achieving perfect training stability.



\---



\## 📊 Training Results



\### Performance Curves

The model displays exceptional stability and smooth convergence. The sudden drop in loss and spike in accuracy around epoch 30 showcases the flawless execution of the learning rate scheduler.



!\[Model Accuracy and Loss](images/accuracy.png)



\### Confusion Matrix

The optimized model excels across almost all 10 classes, maintaining incredibly low cross-class confusion—even significantly mitigating the classic "cat vs. dog" (classes 3 and 5) misclassification issue common in CIFAR-10.



!\[Confusion Matrix](images/confusion\_matrix.png)



\---



\## 🛠️ How to Run



1\. \*\*Clone the repository:\*\*

&#x20;  ```bash

&#x20;  git clone <your-repository-link>



Dataset: Download the official CIFAR-10 Python version and place it in your designated local directory. Update the dataset path in the script accordingly.



Run the script:



Bash

python main.py

