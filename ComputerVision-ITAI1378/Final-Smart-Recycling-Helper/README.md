# Final Project - Smart Recycling Helper

**Course:** ITAI 1378 - Computer Vision and AI  
**Completed:** December 2026  
**Team:** Viktoriya Kurmisheva, Tien Manh Nguyen, and Abraham Barreto  
**Project Type:** Tier 1 - Image Classification

## Overview

For our final Computer Vision project, my team and I developed Smart Recycling Helper, an image classification application that identifies six common waste categories. We built the application using EfficientNet-B0, PyTorch, and Gradio, allowing users to upload a photograph and receive a predicted material category with a confidence score.

This project continued our Midterm Blueprint, where we originally planned the dataset, model, system workflow, and evaluation goals.

## How the Application Works

The application classifies waste into six categories: cardboard, glass, metal, paper, plastic, and trash.

When users upload a photograph, the application resizes and normalizes the image before processing it with our trained EfficientNet-B0 model.

The system displays the predicted category and confidence score. If the highest confidence falls below 50%, it displays "Not sure" instead of giving a definite category.

[View the complete source code, trained model, and application instructions](https://github.com/VI-K13/Final-Smart-Recycling-Helper-ITAI1378)

## Development and Training

We used the TrashNet dataset, which originally contained 2,527 images. During data preparation, we identified and removed six images with conflicting labels, leaving 2,521 images for training, validation, and testing.

We trained EfficientNet-B0 in two stages using transfer learning. The first stage trained the classification layer, while the second fine-tuned part of the pretrained network.

After reviewing the initial model's performance and improving the training process, our test accuracy increased from 86.24% to 88.89%.

## Testing and Results

We evaluated the final model on 378 previously unseen test images.

| Metric | Final Result |
|---|---|
| Test Accuracy | 88.89% |
| Macro F1-score | 0.865 |
| GPU Inference Time | 0.015 seconds |
| Correct Predictions | 336 |
| Incorrect Predictions | 42 |

We met two of our three original performance targets. Our accuracy remained slightly below the 90% goal.

The Trash category was the most challenging, reaching approximately 57.1% recall.

We also tested the Gradio application on seven additional photographs. Five received correct category predictions, showing that the model still struggled with some unfamiliar examples.

[View detailed evaluation results and visualizations](https://github.com/VI-K13/Final-Smart-Recycling-Helper-ITAI1378/tree/main/results)

## Security and Improvements

In addition to model training, we implemented several basic security and monitoring features.

These included password-protected access to Gradio, SHA256 verification of the saved model, removal of EXIF metadata from saved demonstration images, upload limits, and a usage report.

These safeguards were designed for our classroom application rather than a production system.

## My Contributions

This was a three-person project, and we worked together on developing, testing, and documenting Smart Recycling Helper.

My contributions included helping organize the implementation process, troubleshooting technical issues, reviewing model improvements, and working on project documentation.

I explored dataset preparation, transfer learning, confidence thresholds, and the security features added to the application.

I prepared slides 5–7 of our final presentation, covering the model workflow, dataset preparation, and evaluation results.

## Project Files

- [Final Presentation (PDF)](FP_FishVision_Viktoriya_ITAI1378.pdf) - Eleven slides explaining the application, model development, evaluation results, challenges, and future improvements.
- [Complete Project Repository](https://github.com/VI-K13/Final-Smart-Recycling-Helper-ITAI1378) - Jupyter notebook, trained model, Gradio application, evaluation files, documentation, and AI usage logs.
- [Midterm Blueprint](../Midterm-Smart-Recycling-Helper/README.md) - The original proposal and development plan.

## How to Run

The project was developed in Google Colab using Python, PyTorch, Torchvision, and Gradio.

The original repository includes the completed notebook and saved EfficientNet-B0 checkpoint.

Users can either run the full training and evaluation workflow or load the saved model to test the Gradio application without retraining.

The repository README explains both options, including the required setup steps and model files.

## What I Learned

This project helped me understand how to turn a computer vision proposal into a working application. I learned how dataset quality, model training, evaluation metrics, and real-world testing affect classification performance.

I also learned why accuracy alone cannot fully describe a model's reliability. Examining the confusion matrix, individual categories, and incorrect predictions helped us identify weaknesses that we would need to address in future versions.

Working on the application showed me how security, privacy, and documentation contribute to building a more complete AI system.

## References

The [original project repository](https://github.com/VI-K13/Final-Smart-Recycling-Helper-ITAI1378#references) includes references to the TrashNet dataset and PyTorch EfficientNet-B0 documentation.
