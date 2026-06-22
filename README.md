# Qwen 2.5 LoRA Fine-Tuning

## Overview

This project demonstrates parameter-efficient fine-tuning (PEFT) of Qwen2.5-0.5B-Instruct using LoRA on the Alpaca instruction-following dataset.

The goal was to adapt a pretrained language model while training only a small fraction of its parameters.

## Model

* Base Model: Qwen2.5-0.5B-Instruct
* Parameters: 495M
* Fine-Tuning Method: LoRA (PEFT)

## Dataset

* Dataset: Alpaca Cleaned
* Training Samples: 5,000

## LoRA Configuration

* Rank (r): 8
* Alpha: 16
* Dropout: 0.05

## Training Statistics

* Trainable Parameters: 1,081,344
* Total Parameters: 495,114,112
* Trainable Percentage: 0.22%
* Epochs: 2
* Learning Rate: 2e-4
* Training Time: ~17 minutes

## Results

Example Prompt:

Explain gradient descent.

Example Output:

Gradient descent is an optimization algorithm used to minimize a function by iteratively adjusting parameters in the direction of the negative gradient. In machine learning, it is commonly used to reduce prediction error and improve model performance.

## Technologies Used

* Python
* Hugging Face Transformers
* PEFT
* TRL
* PyTorch
* Datasets

## Future Improvements

* Train on larger instruction datasets
* Evaluate using benchmark tasks
* Compare LoRA against full fine-tuning
* Deploy as an interactive chatbot
