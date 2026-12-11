---
layout: study_note
title: "Intro to Large Language Models"
course_id: llms
chapter_number: 1
date: 2026-12-07
description: "Introduction to Large Language Models: the core technical component behind systems like ChatGPT, Claude, and Bard."
reading_time: 60
permalink: /study-notes/andrej_karpathy/chapter-01/
navbar_title: Study Notes
tags:
  - LLMs
---

## 1. What is Large Language Model (LLM)?

In a simplified example, a large language model can be represented by two essential files:

**Parameters (weights) file**: Stores the learned parameters of the neural network.
**Runtime code**: Implements the neural network architecture and executes the model using those parameters.

<ins>A. Parameters (weights)</ins>
- Parameters are the learned numerical values (weights) inside a neural network.
- They determine how the model processes input and generates output.
- Each parameter is stored using FP16 (16-bit floating-point) precision.
- Each parameter therefore occupies 2 bytes.

For Llama 2 70B:

70B x 2 bytes = 140 GB

Therefore, the model's weights require approximately 140 GB of storage.

<ins>B. Runtime code</ins>

The runtime code is responsible for executing the neural network.
- It implements the model architecture and forward-pass computations.
- It loads the learned weights.
- It processes input tokens and generates output tokens.
- It can be implemented in different programming languages, such as C or Python.

Once you have the model weights and runtime code, you can run the model locally.

<img width="694" height="448" alt="image" src="https://github.com/user-attachments/assets/07d0a0d5-77f5-45e7-9ee9-28a0a8a97e24" />

## 2. Model Training

<span style="color: #FF8E32;"> Training an LLM is similar to compressing a large portion of the Internet into the model's parameters (weights).</span>

Using Llama 2 70B as an example, the training process involves three major components:

1. Training data: Collect a massive amount of text from the Internet, typically through web crawling.
2. Computing resources: Use a large GPU cluster to process the training data.
3. Training process: Train the neural network to learn patterns and relationships in the text, producing billions of parameters.

The model does not store an exact copy of the training dataset. Instead, it learns patterns, relationships, facts, and linguistic structures that are encoded in its parameters.

For modern frontier models, training can require:
- Much larger datasets.
- Much larger GPU clusters.
- Significantly longer or more intensive training runs.
- Tens or potentially hundreds of millions of dollars.
  
### 2.1 What is the neural network actually learning?

At its core, a traditional language-model training objective is next-token prediction.

The neural network receives a sequence of text and attempts to predict what token comes next.

<img width="763" height="421" alt="image" src="https://github.com/user-attachments/assets/99371c23-2a6f-48e4-aeaf-4ab2cdeb2d6f" />

Better prediction requires the model to learn a tremendous amount of information about the world and compress it to the paramters

## 3. Model Inference

Once the LLM Model is trained, the model inference is simple:

The process is iterative:
1. Provide an initial prompt to the model.
2. The neural network predicts probabilities for the next token.
3. Select (sample) a token from the probability distribution.
4. Append the selected token to the existing sequence.
5. Feed the updated sequence back into the model.
6. Repeat until the model finishes generating its response.

This process is called **autoregressive generation**: each newly generated token becomes part of the context used to predict subsequent tokens.

<span style="color: #FF8E32;">  LLMs generate text by mimicking their training data .</span>

## 4. Transformer Model Architecture

The neural network architecture used by modern LLMs is called the **Transformer**.

We understand the mathematical architecture of LLMs, but we don't fully understand how billions of parameters work together to produce intelligent behavior.

<img width="812" height="445" alt="image" src="https://github.com/user-attachments/assets/9ce52f72-28e9-425f-b758-9426cb58b91e" />


## 5. Finetuning into an Assistant
