## Project Summary

In this project, I built a complete YOLOv8 object detection pipeline in Google Colab. I started from a blank notebook and ended with a trained model that can detect multiple object classes, evaluate its performance, and run inference on new images.

## Environment and Setup

I began by setting up a fresh Colab environment and installing the Ultralytics YOLO package, which provides the YOLOv8 models and Python API. I then mounted my Google Drive and created a dedicated project directory so that all runs, weights, and prediction images are saved persistently instead of being lost when the Colab runtime resets.

## Dataset and Configuration

For this first version of the project, I used the COCO128 dataset, a lightweight subset of COCO that is already formatted for YOLO. I relied on a YAML configuration file to specify the training and validation image folders and the list of class names. With this setup, I can later switch to any custom dataset simply by updating the YAML file without changing the core training code.

## Model Training and Validation

I loaded a pretrained YOLOv8 model (the small “n” variant) and fine‑tuned it on COCO128 using a fixed image size and number of epochs. During training, the model iteratively adjusted its weights to minimize detection and classification losses. After training, I ran validation with `model.val()` to compute metrics such as precision, recall, and mAP@50/95, confirming that the model achieved strong performance on many of the object categories in the dataset.

## Inference and Visualization

To verify the end‑to‑end pipeline, I ran inference on a sample image (a street scene with a bus) using `model.predict()` with saving enabled. The model produced detections for objects like people, a bus, and a stop sign, and I displayed the saved output image from the `runs/detect/predict` directory inside Colab. This confirmed that my workflow—from setup and training through evaluation and real‑world predictions—works correctly and can be reused or extended for future custom object detection tasks.
