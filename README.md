SAR Image Colorization for Comprehensive Insight using Deep Learning

Smart India Hackathon 2024 
(Winning Project 🏆)

---------------------------------------------------
Details :

Problem Statement ID - 1733
Title - SAR Image Colorization for Comprehensive Insight using Deep Learning Model
Theme - Space Technology
PS Category - Software
Team ID - 34005
Team Name - Sarva-Conquerors
Team Lead - Krushna Thakare

----------------------------------------------------

Project Overview :

Synthetic Aperture Radar (SAR) imagery plays a crucial role in space and remote sensing applications due to its ability to capture data under all weather and lighting conditions. However, SAR images are inherently grayscale and difficult to interpret for non-experts, limiting their usability in rapid decision-making.

This project presents a deep learning-based SAR image colorization framework that converts grayscale SAR images into optical-like color images, significantly enhancing interpretability while preserving structural and semantic information.

The solution was designed, implemented, and evaluated as part of Smart India Hackathon 2024, addressing a real-world national-level problem under the Space Technology theme.

----------------------------------------------------

Proposed Solution :

We propose a GAN-based deep learning architecture that learns a mapping from grayscale SAR images to realistic RGB optical representations.

Key Contributions :

-Dual-branch feature extraction for enhanced learning
-Attention-based fusion for structural consistency
-Adversarial training for realistic color generation
-End-to-end automated colorization pipeline
-The model enables faster, intuitive, and accurate interpretation of SAR data without      
 requiring expert manual analysis.

 ----------------------------------------------------

Dataset : Folder Named "SAC"

We constructed a dataset by dividing high-resolution Sentinel-1 and Sentinel-2 SAR images into 256×256 patches. The dataset was split using a 60:20:20 ratio for training, validation, and testing. Specifically, our model was trained on 126 training images and validated on 42 validation images for both SAR and optical domains, maintaining equal numbers for each.
For testing, we used the remaining 42 images from each domain and evaluated the model performance using SSIM and PSNR metrics. T

-------------------------------------------------------------

Dependencies :

pip install -r requirements.txt

