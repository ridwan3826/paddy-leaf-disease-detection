# Paddy Leaf Disease Detection: A Comparative Transfer-Learning Study

Undergraduate thesis project (2024), Department of Computer Science and Engineering, Daffodil International University, Dhaka, Bangladesh.

## Overview

This project compares eight convolutional neural network architectures for classifying four paddy-leaf disease classes from field images. The dataset contained 826 images, expanded to 2,563 through data augmentation.

The motivation came from a practical problem: models that score highly on clean, controlled test sets can fail on unseen photographs taken by farmers in real field conditions. This project therefore focuses not only on accuracy, but also on robustness and real-world evaluation.

## Models compared

- VGG16
- VGG19
- MobileNetV2
- DenseNet
- ResNet-50
- Xception
- Inception-V3
- Customised Inception-V3

## Results

| Model | Accuracy |
|---|---:|
| MobileNetV2 | 97% |
| Customised Inception-V3 | 93% |
| DenseNet (lowest) | 87% |

MobileNetV2 achieved the best accuracy while remaining lightweight, making it the most practical candidate for deployment on low-resource devices.

## Supervision

- Supervisor: Rahmatul Kabir Rasel Sarker
- Co-supervisor: Mohammad Jahangir Alam

## Author

Md. Ridwan — B.Sc. in Computer Science and Engineering, Daffodil International University (2024). Research interests: robust and explainable computer vision, domain shift, efficient deep learning, agricultural image analysis, and data-driven AI for real-world problems.
