# AI-Powered Cybercrime Complaint Analysis System

## Overview
This project focuses on analyzing cybercrime complaints using Artificial Intelligence and Machine Learning techniques.  
It is designed to process and understand complaints submitted in multiple formats, helping in automated complaint analysis and categorization.

The project is implemented as an academic prototype with the primary focus on building and demonstrating the AI processing pipeline rather than production deployment.

---

## Project Structure

---

## Technical Approach
The system follows a multi-stage AI pipeline:

- Text preprocessing and normalization
- Optical Character Recognition (OCR) for image-based complaints
- Language detection for multilingual inputs
- Feature extraction using NLP techniques
- Machine learning-based complaint classification and analysis

---

## Input Modalities Supported
The system is designed to handle **multimodal cybercrime complaints**, including:

- **Text-based complaints** ✅  
- **Image-based complaints using OCR** ✅  
- **Voice-based complaints** ❌ *(planned but not fully implemented)*  

### Voice Input Limitation
At the current stage, voice input processing is **not operational** due to execution and environment limitations within the notebook-based setup.

The speech-to-text pipeline is included in the project design; however, live voice input is not demonstrated in this implementation.  
This limitation does not affect the core objective of the project, which is to demonstrate AI-driven analysis of cybercrime complaints using text and image modalities.

---

## Demonstration
All demonstrations are implemented **inside the Jupyter Notebook** using code outputs and visualizations.

There is **no standalone web application** for this project.  
The notebook itself serves as the primary interface for showcasing the system workflow.

---

## How to Run the Project

1. Install the required dependencies:
```bash
pip install -r requirements.txt
