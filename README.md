# Vision-Language-Recipe-Generator
A multimodal AI system integrating computer vision and large language models for food recognition and recipe generation.
## Overview

This project explores a vision-language pipeline that combines object detection, image classification, and large language models to generate structured recipes from food images.

## Pipeline
```text
Input Food Image
        |
        v
YOLO-based Ingredient Detection
        |
        v
ResNet50 Ingredient Classification
        |
        v
LLM-based Recipe Generation
        |
        v
Structured Recipe Output
```

## Features

- Food ingredient detection using YOLO
- Ingredient classification using ResNet50
- LLM-based recipe generation
- Prompt engineering for structured outputs
- End-to-end multimodal AI pipeline

## Technologies

- Python
- PyTorch
- YOLO
- ResNet50
- Large Language Models (LLM)
- Computer Vision
- Natural Language Processing

## Project Structure
```
Vision-Language-Recipe-Generator/
├── main.py
├── notebooks/
│   └── 1517team11_final.ipynb
├── results/
│   └── evaluation figures
├── requirements.txt
└── README.md
```

## Results

The system integrates visual understanding and language generation into a complete multimodal workflow.

## Future Improvements

- Retrieval-Augmented Generation (RAG)
- Better multimodal embedding models
- Improved recipe generation evaluation
