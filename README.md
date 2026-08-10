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

## Key Contributions

- Contributed to the development of a multimodal AI pipeline integrating object detection, image classification, and large language model generation.
- Integrated YOLO-based ingredient detection and ResNet50-based classification outputs into the LLM recipe generation workflow.
- Designed prompt templates and output post-processing strategies to guide the LLM in generating structured recipes.
- Conducted system integration and debugging to resolve data format inconsistencies between computer vision and language generation modules.
  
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

### Model Evaluation

The computer vision components were evaluated using classification and detection metrics.

#### Confusion Matrix

![Confusion Matrix](results/confusion_matrix.png)

#### Precision-Recall Curve

![Precision-Recall Curve](results/PR_curve.png)

#### Prediction Example

![Prediction Example](results/val_batch2_pred.jpg)

## Example

### Input Image

![Example Food Image](examples/98_15345.jpg)

The detected and classified ingredients are passed to the LLM-based generation module to produce a structured recipe.

See the generated output in [`recipes_output.md`](examples/recipes_output.md).

## Future Improvements

- Incorporate Retrieval-Augmented Generation (RAG) for knowledge-enhanced recipe generation.
- Explore multimodal embedding models for improved image-text alignment.
- Improve generation quality evaluation using automated metrics.
