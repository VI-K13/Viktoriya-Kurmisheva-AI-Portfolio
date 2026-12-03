# Computer Vision | ITAI 1378

**Computer Vision and AI | Houston City College**

## Overview

This folder contains my Computer Vision coursework and projects completed at Houston City College.

Throughout this course, I explored how artificial intelligence can process, analyze, and interpret visual information. I started with GitHub and Jupyter Notebooks, then moved on to image processing, machine learning, neural networks, object detection, segmentation, and video analysis. My assignments and labs document the experiments I completed, the challenges I faced, and what I learned while working with different computer vision technologies.

## Featured Final Project

### Smart Recycling Helper

For our final project, my teammates Tien Manh Nguyen, Abraham Barreto, and I developed Smart Recycling Helper, an image classification application that recognizes six waste categories from photographs.

We used **EfficientNet-B0, PyTorch, and Gradio** to train a model and create an interface where users can upload an image and receive a predicted material category with a confidence score.

Our final model achieved **88.89% test accuracy** and a **0.865 macro F1-score** on 378 held-out test images. We also added a confidence threshold to flag uncertain predictions and implemented basic security and monitoring features.

The project began as a Midterm Blueprint and became a working proof of concept through dataset preparation, transfer learning, evaluation, and application development.

- [View My Final Project](Final-Smart-Recycling-Helper/)
- [Explore the Complete Project Repository](https://github.com/VI-K13/Final-Smart-Recycling-Helper-ITAI1378)

## Midterm Project

### Smart Recycling Helper - The Blueprint

For our midterm project, we developed the original proposal for Smart Recycling Helper.

We selected the TrashNet dataset, planned to use transfer learning with EfficientNet-B0, designed the image classification workflow, and established goals for accuracy, macro F1-score, and inference time.

The blueprint helped us organize our ideas, identify possible challenges, and plan how to evaluate the application before building it.

- [View My Midterm Project](Midterm-Smart-Recycling-Helper/)
- [Explore the Original Midterm Repository](https://github.com/VI-K13/Midterm_ITAI_1378_smart-recycling-helper_proposal)

## Assignments

These assignments introduced me to the tools, concepts, and image formats used in computer vision before I began working on more advanced programming labs.

| Assignment | Topic |
|---|---|
| [Assignment 01](A01-GitHub-and-Jupyter-Notebook/) | GitHub, Jupyter Notebook, Google Colab, and version control |
| [Assignment 02](Assignment-02-Image-Processing-Adventure-Quest/) | Image Processing Adventure Quest - JPEG, PNG, BMP, and TIFF image formats |

Assignment 01 helped me practice creating a Jupyter Notebook, running Python code, and organizing files through GitHub branches and commits.

For Assignment 02, my team created *The Royal Banquet Menu*, a creative presentation that explained different image formats through illustrated food examples.

## Laboratory Work

These labs allowed me to apply computer vision concepts through research, programming, experiments, and model evaluation. I worked with both traditional image processing techniques and more advanced AI models.

| Lab | Topic |
|---|---|
| [Lab 01](Lab-01-Real-World-Computer-Vision-Applications/) | Real-world computer vision applications and diabetic retinopathy screening |
| [Lab 02](Lab-02-Image-Processing-Fundamentals/) | Image processing fundamentals, filters, and transformations |
| [Lab 03](Lab-03-Image-Classification-SVM/) | Image classification using Support Vector Machines |
| [Lab 04](Lab-04-Chihuahua-vs-Muffin-Classification/) | Fully connected neural networks and parameter experiments |
| [Lab 05](Lab-05-CNN-Chihuahua-vs-Muffin/) | Convolutional neural networks and image classification |
| [Lab 06](Lab-06-Object-Detection-and-Segmentation/) | Object detection and segmentation using YOLO11 and SAM 2 |
| [Lab 08](Lab-08-Vision-Transformers-and-VLMs/) | Vision Transformers, Vision Language Models, and visual question answering |
| [Lab 09](Lab-09-Visual-Monitoring-Agent/) | Visual monitoring agents, reasoning rules, memory, and safety alerts |
| [Lab 10](Lab-10-Video-Analysis-and-Object-Tracking/) | Video analysis and object tracking using YOLOv8n and ByteTrack |
| [Lab 11](Lab-11-Model-Optimization-and-Deployment/) | Model optimization, inference performance, and FastAPI testing |

Labs 08–11 were optional bonus assignments that allowed me to explore additional topics beyond the required coursework.

The programming labs include Jupyter Notebooks, documentation, and experimental results. Some assignments also include separate reflection journals. Lab 01 was a research assignment focused on understanding how computer vision supports medical screening rather than developing a model.

## Technologies and Skills

During this course, I gained hands-on experience with:

- **Programming and Development:** Python, Jupyter Notebook, Google Colab, GitHub, and version control
- **Image Processing:** NumPy, Pillow, OpenCV, filters, image transformations, and contrast enhancement
- **Machine Learning:** Scikit-learn, Support Vector Machines, classification, and performance evaluation
- **Deep Learning:** PyTorch, Torchvision, CNNs, EfficientNet-B0, and transfer learning
- **Computer Vision:** YOLO, SAM 2, object detection, image segmentation, and video tracking
- **Vision Language Models:** Hugging Face Transformers, SmolVLM, visual question answering, and prompt experimentation
- **Application Development:** Gradio, FastAPI, model optimization, and API testing
- **Practical Skills:** Data preprocessing, visualization, troubleshooting, experimentation, documentation, and teamwork

## What I Learned

This course helped me understand how computers interpret visual information and how different AI models approach image-related tasks. I started by learning how to organize programming projects using GitHub and Jupyter Notebooks, then moved on to image transformations, classification models, and object detection.

One of the most important lessons was that model performance involves more than achieving high accuracy. I learned to compare different approaches, examine evaluation metrics, investigate incorrect predictions, and understand why some models perform well on certain images but struggle with others.

Working on Smart Recycling Helper gave me the opportunity to connect what I had learned into one application. My team and I prepared a dataset, trained and improved a model, evaluated its performance, and developed a Gradio interface. We encountered challenges with data quality, training behavior, and unfamiliar images, which helped me understand the importance of testing and improving an AI system instead of assuming the first version will work perfectly.

The bonus labs introduced me to additional technologies, including Vision Language Models, visual monitoring agents, object tracking, and model deployment. These experiences helped me understand how computer vision connects to larger AI applications and why reliability, performance, and human oversight matter when developing practical solutions.
