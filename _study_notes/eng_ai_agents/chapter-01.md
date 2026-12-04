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

MRKL introduced a modular architecture that connects language models with specialized external tools.

The model determines which external expert or tool should handle a particular request.

For example:
- Weather question → Weather API
- Coding task → Python programming tool
- Mathematical problem → Calculator

This allows the model to delegate tasks to specialized tools instead of attempting to solve everything by itself.

## 1.3 The Emergence and Evolution of LLM-Based Agents (2022–Present)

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

### 2.1 What does reasoning mean?

For LLMs: intermediate generations that imitate various (but not all) human mental processes 
For agents: internal actions that update the agent’s own state

