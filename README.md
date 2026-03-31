📌 Project Title

Diabetic Foot Ulcer Tissue Segmentation and BWAT-Based Clinical Decision System

🩺 Overview

This project presents a deep learning-based system for automatic analysis of diabetic foot ulcers (DFU). The proposed approach goes beyond traditional image segmentation by integrating clinical decision support using the Bates-Jensen Wound Assessment Tool (BWAT).

The system identifies different wound tissues and translates the results into clinically meaningful insights, helping in better wound assessment and treatment planning.

🚀 Key Features
🔹 Tissue Segmentation
Automatically segments DFU images into:
Granulation
Slough
Necrosis
🔹 Two-Stage Pipeline
Wound detection/localization
Tissue segmentation
🔹 Tissue Percentage Calculation
Computes the proportion of each tissue type for objective analysis
🔹 BWAT Scoring System
Generates wound assessment scores based on segmented tissues
🔹 Clinical Alerts
Provides alerts (e.g., need for debridement when slough exceeds threshold)
🔹 Interactive Interface
Built using Gradio for easy user interaction
🧠 Tech Stack
Python
Deep Learning (PyTorch / TensorFlow)
Computer Vision
Gradio (for UI)
📊 Dataset
DFU images with annotated tissue classes
Tissue categories:
Granulation
Slough
Necrosis

(You can update this section with dataset source if needed)

🎥 Demo

A demo video of the system is available showing:

Input image
Segmentation output
Tissue analysis
BWAT score and alerts
🎯 Motivation

Most existing works focus only on pixel-level segmentation.
This project aims to bridge the gap between AI models and clinical practice by converting segmentation outputs into actionable medical insights.

📈 Future Work
Improve model accuracy with larger datasets
Validation with clinical experts
Edge deployment for real-time offline usage
Integration into hospital workflows
🤝 Contributions

Contributions, suggestions, and feedback are welcome!

📬 Contact

Feel free to connect for collaboration or discussion.
