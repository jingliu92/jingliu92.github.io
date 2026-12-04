---
layout: study_note
title: "Introduction — What Are Agentic Systems?"
course_id: eng_ai_agents
chapter_number: 1
date: 2026-12-02
description: "A brief history of agents, and the anatomy of an agent: LLM core, reasoning, memory, tools, and environment."
reading_time: 20
permalink: /study-notes/eng_ai_agents/chapter-01/
navbar_title: Study Notes
tags:
  - ai-agents
---

# Overview

Why Engineering AI agents? See my post on [Engineering AI Agents: Bridging LLM Intelligence and Systems Engineering]({{ '/blog/engineering-ai-agents/' | relative_url }})

Learning Objective: Get familiar with an agent loop on top of LLMs, key components of agents, and problems about agent training and eval 

# 1. History of agent

<img width="2172" height="724" alt="image" src="https://github.com/user-attachments/assets/6b8a674a-b136-42a4-aaf0-e35b8777307d" />

## 1.1 RL Era
<img width="1058" height="518" alt="image" src="https://github.com/user-attachments/assets/0a6cfc9e-1263-4ef3-ab88-75ac51063fb8" />
Note: Deep Q Network (DQN)

## 1.2 LLMs Era

The major shift in the LLM era was the introduction of LLMs built on <span style="color: #0072B5;"> Transformer architectures.</span>, which brought two important capabilities: **reasoning and tool use**.

<img width="993" height="547" alt="image" src="https://github.com/user-attachments/assets/b548a2d4-86ce-434d-b570-99d7e574f37d" />

### 1.2.1 In-Context Learning (GPT-3)

One of the first impressive capabilities of LLMs was [in-context learning](https://www.prompthub.us/blog/in-context-learning-guide).

- Users can describe a task through natural language instructions.
- They can provide a few examples (few-shot learning) to demonstrate the expected output.
- The model learns to follow the pattern and perform the task.

In-context learning does not require gradient updates or retraining. The model performs the task based on the instructions and examples provided in the prompt.

### 1.2.2 Chain-of-Thought (CoT) Prompting

[LLMs can also be prompted to reason through problems step by step](https://aws.amazon.com/what-is/chain-of-thought-prompting/).

- Break complex problems into intermediate reasoning steps.
- Work through the problem rather than immediately generating an answer.
- Improve accuracy on certain reasoning tasks.
### 1.2.3 Tool Use: WebGPT

# Types of Machine Learning

## Supervised Learning

Supervised learning uses labeled training data.

## Unsupervised Learning

Unsupervised learning identifies patterns in unlabeled data.

# Summary

This chapter introduces the fundamental concepts of machine learning.
Class Schedule
