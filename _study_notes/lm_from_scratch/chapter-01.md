---
layout: study_note
title: "Deep Dive into LLMs like ChatGPT"
course_id: lm_from_scratch
chapter_number: 0
date: 2026-12-04
description: "Andrej Karpathy's YouTube Video about the Large Language Model (LLM) AI technology that powers ChatGPT and related products."
reading_time: 75
permalink: /study-notes/lm_from_scratch/chapter-01/
navbar_title: Study Notes
tags:
  - LLMs
---

# 1. Pretraining 
## 1.1 Download and preprocess the internet

<img width="1484" height="728" alt="image" src="https://github.com/user-attachments/assets/2363434b-1752-4069-9c42-0a22617af82a" />

Q. how to represent the txt get from online
step 1. txt ----- bits 

• 1 byte (8 bits): Standard English letters, numbers, and basic punctuation (A, z, 1, ?).
• 2 bytes (16 bits): Accented Latin letters, Greek, Cyrillic, Arabic, and Hebrew (é, ñ, Ω).
• 3 bytes (24 bits): Most Asian scripts (Chinese, Japanese, Korean) and common symbols (€, 한, 字).
• 4 bytes (32 bits): Emojis and rare historical scripts (🚀, 😊).

step 2. we don't want 2 symboles and extremely long sequences, we want more symboles and shorter sequences, group 8 bits in to 1 byte, and it will be 256 (0-255) possible combinations of how these bits are on and off

then transfer the sequences to bytes

<img width="830" height="530" alt="image" src="https://github.com/user-attachments/assets/cdb7aa16-c778-48d3-87c5-b655ca2ddd00" />

step 3. continue shrink the sequence-tokennization (look for consecutive bytes or symobles that are very common and group them into a new symonle, )

statistical token toddlers



