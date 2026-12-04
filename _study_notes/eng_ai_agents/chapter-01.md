---
layout: study_note
title: "Introduction — What Are Agentic Systems?"
course_id: eng_ai_agents
chapter_number: 1
date: 2026-12-02
description: "A brief history of agents, and the anatomy of an agent: LLM core, reasoning, memory, tools, and environment."
reading_time: 75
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

The major shift in the LLM era was the introduction of LLMs built on <span style="color: #005000;"> Transformer architectures.</span>, which brought two important capabilities: **reasoning and tool use**.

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

LLMs have limitations because they primarily rely on knowledge encoded in their model parameters. <span style="color: #005000;"> WebGPT </span> demonstrated how language models could use a web browser to retrieve online information rather than relying entirely on internal knowledge.

This opened the door to **browser-based agents** that can interact with external information sources.

### 1.2.4 MRKL: Modular Reasoning, Knowledge, and Language

[MRKL](https://arxiv.org/pdf/2205.00445) introduced a modular architecture that connects language models with specialized external tools.

<img width="523" height="680" alt="image" src="https://github.com/user-attachments/assets/c510bd02-9ac3-4043-9fc4-2cb722b9a780" />


The model determines which external expert or tool should handle a particular request.

For example:
- Weather question → Weather API
- Coding task → Python programming tool
- Mathematical problem → Calculator

This allows the model to delegate tasks to specialized tools instead of attempting to solve everything by itself.

## 1.3 The Emergence and Evolution of LLM-Based Agents

The emergence of modern AI agents was made possible by two important prerequisites: **LLM reasoning capabilities and tool use**. The next breakthrough was combining these capabilities into systems that can continuously think, act, and observe.

<img width="1053" height="579" alt="image" src="https://github.com/user-attachments/assets/79991645-fed7-4bbc-96cd-206f933f6acd" />

### 1.3.1 ReAct: Reasoning + Acting

ReAct introduced an important change in how LLMs interact with tasks. Instead of thinking once and immediately generating an answer, the model follows an iterative loop as it continuously reason, take actions, observe feedback, and adjust their next actions until the task is completed.

### 1.3.2 Two Dimensions of Agent Improvement
 
- <ins>Stronger Foundation Models<ins>: More capable LLMs enable agents to reason better, make fewer mistakes, and handle longer tasks.
- <ins>Better Agent Engineering<ins>: Improvements in agent architectures, tool integration, and execution enable agents to accomplish increasingly complex real-world tasks.

# 2. Agent Architectures

An LLM agent is more than just a language model. It is a system built around an LLM that can reason, plan, remember previous interactions, use tools, and interact with an external environment.

<img width="1026" height="537" alt="image" src="https://github.com/user-attachments/assets/d990707e-ff09-4846-b849-02b1bd7d85fa" />

## 2.1 Planning & Reasoning--CoT, ReAct, and Reflexion

<span style="color: #005000;"> Planning and reasoning </span>  are essential components of LLM agents. They enable agents to decide what to do, break complex tasks into smaller steps, evaluate observations, and adjust their actions.

### 2.1.1 What does reasoning mean?

For LLMs: intermediate generations that imitate various (but not all) human mental processes 
For agents: internal actions that update the agent’s own state

Reasoning provides two important benefits:
1. **Generalization**: The same reasoning process can be applied to similar situations.
2. **Alignment and interpretability**: We can better understand why an agent takes a particular action, making its behavior easier to inspect and improve.

### 2.1.2 Comparing ReAct with COT, Self-Consistency (SC)

<ins>CoT<ins>encourages LLMs to work through problems using intermediate reasoning steps rather than immediately producing an answer. However, CoT has limitations. A model can produce convincing reasoning that is factually incorrect. This is particularly problematic when a task requires external information. 

<ins>ReAct<ins> combines reasoning with external actions in an iterative loop. Unlike CoT, which primarily reasons using information already available to the model, ReAct allows the model to interact with external environments and retrieve new information. ReAct can reduce hallucinations by grounding reasoning in external observations. However, it does not eliminate reasoning errors or incorrect search results.

Self-Consistency (SC) is an improvement to CoT prompting. Instead of generating only one reasoning path, the model generates multiple possible reasoning paths and aggregates their final answers. The most consistent answer is selected, often through majority voting. <ins>Multiple reasoning attempts can improve the reliability of the final answer <ins>.

<img width="798" height="433" alt="image" src="https://github.com/user-attachments/assets/3a22c18a-4e00-445c-a063-a065eb634846" />

**Reasoning errors vs. hallucinations**

<img width="804" height="112" alt="image" src="https://github.com/user-attachments/assets/552c5892-f3bc-4929-85c8-415784e7f490" />

**ReAct vs. Chain-of-Thought**
The key difference is that ReAct introduces an iterative interaction loop, while Chain-of-Thought (CoT) is generally a single reasoning pass.

### 2.1.3 Reflexion-Agents Learning from Feedback

Reflexion introduces a self-reflection mechanism that allows agents to learn from previous mistakes through natural-language feedback.

The process involves three main components:
- **Actor**: Generates actions and task trajectories.
- **Evaluator**: Evaluates whether the outcome is correct or incorrect.
- **Self-reflection**: Analyzes mistakes and generates feedback that can guide future attempts.

How Reflexion works
1. The agent performs a task and generates a trajectory.
2. An evaluator assesses the result.
3. The agent reflects on what went wrong.
4. The reflection is stored as experience or guidance.
5. The agent uses this feedback in subsequent attempts.

<img width="833" height="277" alt="image" src="https://github.com/user-attachments/assets/cce384e3-b2ee-4b0b-91a2-b5e65460b18d" />

Reflexion can distill failed trajectories into useful experiences, guidelines, or reward signals for future behavior.

**Does self-reflection require fine-tuning or training?**

No. Reflection and similar self-reflection techniques generally do not require fine-tuning or gradient updates.

- They are primarily implemented through prompting.
- The model reviews its previous actions and outcomes.
- It uses the reflection prompt to identify mistakes and adjust its future behavior.

**Is reflection a form of model distillation?**

No. In Reflexion, distillation means summarizing past experiences into reusable lessons, not classical knowledge distillation.

<img width="806" height="201" alt="image" src="https://github.com/user-attachments/assets/322c7836-c274-43b8-89e2-aea0de7cf1a2" />

