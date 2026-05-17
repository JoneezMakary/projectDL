Medical Image Classification:
 Chest X-Ray (Pneumonia Detection)This project focuses on detecting Pneumonia from chest X-ray images using Deep Learning and Transfer Learning with the DenseNet121 architecture in PyTorch.
 Problem DescriptionPneumonia is a serious lung infection caused by bacteria, viruses, or fungi. Early detection through chest X-rays is crucial for effective treatment. However, manual analysis requires expert radiologists and can be time-consuming.Objective:
Build an automated system that classifies chest X-ray images into NORMAL or PNEUMONIA using deep learning.
Model Approach & Improvements:
Architecture: DenseNet121, pre-trained on ImageNet, with a custom classifier on top.
Techniques: Data Augmentation (random flips, rotations) and Dropout (0.5) to reduce overfitting.
Training: Learning Rate Scheduler (ReduceLROnPlateau) used to improve training stability over 15 epochs.
 DatasetThe project uses the Chest X-Ray Images (Pneumonia) dataset from Kaggle:
Chest X-Ray Images (Pneumonia) DatasetThe dataset is divided into train, val, and test folders containing chest X-ray images in JPEG format.
 Results & ComparisonTwo experiments were run for 15 epochs each using different optimizers:| Optimizer | Test Accuracy | Test Loss |
 SGD with Momentum (LR=0.01, Momentum=0.9) | 85.42% | 0.4397 |
 Adam (LR=0.0001) | 84.13% | 0.3793 |Insights:
SGD achieved a higher accuracy, likely benefiting from momentum to find better minima.
Adam showed lower loss, suggesting more confident and stable predictions.
 How to Run the ProjectYou can run this project locally or on Google Colab by following these steps:1. Prerequisites & DependenciesMake sure Python is installed, then install the required libraries:pip install torch torchvision matplotlib pandas pillow
