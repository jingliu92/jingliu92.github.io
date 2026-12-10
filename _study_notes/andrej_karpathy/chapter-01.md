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
