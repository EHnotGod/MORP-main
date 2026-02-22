# Writing Framework

**Aligning Cyber Space with Physical World: A Comprehensive Survey on Embodied AI**

---

## 1. Motivation & Problem Definition

### 1.1 Why Embodied AI

* AGI requires interaction with the physical world
* Difference between disembodied AI vs embodied AI
* Cyber space ↔ Physical world alignment
* Multi-modal large models (MLMs) + world models as new paradigm 

### 1.2 Capability Requirements of an Embodied Agent

An embodied agent must:

* Understand language intent
* Actively explore environment
* Multi-modal perception
* Execute long-horizon actions 

### 1.3 Survey Perspective (Core Taxonomy)

The survey organizes embodied AI into **6 layers**:

1. Embodiments (robots)
2. Simulators
3. Embodied perception
4. Embodied interaction
5. Embodied agent (reasoning & planning)
6. Sim-to-Real transfer 

👉 这其实是论文真正的主线（不是I~IX）

---

## 2. Physical Carrier Layer — Embodied Robots

**Goal:** What bodies AI can control

### 2.1 Robot Morphology Taxonomy

* Fixed-base manipulators
* Wheeled robots
* Tracked robots
* Legged robots
* Humanoid robots 

### 2.2 Capability vs Limitation

* Precision vs mobility trade-off
* Terrain adaptability
* Dexterity vs stability

👉 逻辑作用：定义 “intelligence must live inside a body”

---

## 3. Training Environment Layer — Embodied Simulators

**Goal:** Where agents learn

### 3.1 General Simulators

* physics accuracy
* rendering quality
* reinforcement learning support

### 3.2 Real-Scene Simulators

* photo-realistic
* dataset-driven environments

### 3.3 Role in Embodied Learning

* safe exploration
* scalable data generation
* benchmark evaluation

👉 逻辑作用：连接现实与学习（数据来源）

---

## 4. Cognitive Input Layer — Embodied Perception

**Goal:** How agent understands the world

### 4.1 Active Visual Perception

* exploration policy
* map building
* object discovery

### 4.2 Vision-Language Navigation

* instruction following
* grounding language to space

### 4.3 Multi-modal Representation Alignment

* vision + language + state fusion 

👉 这是 perception → reasoning 的接口层

---

## 5. Interaction Layer — Embodied Interaction

**Goal:** How agent affects the environment

### 5.1 Human-Robot Interaction

* instruction understanding
* collaborative tasks

### 5.2 Object Manipulation

* affordance reasoning
* tool usage

### 5.3 Feedback Loop

Perception → Action → Environment → New Perception

👉 这里开始形成闭环智能

---

## 6. Intelligence Core — Embodied Agent

**论文真正核心部分**

### 6.1 Agent Architecture

ABC model:

* A: Brain (world model)
* B: Body (actuator)
* C: Cross-modal sensors 

---

### 6.2 Planning Mechanisms

* Task decomposition
* Long-horizon reasoning
* Memory usage

### 6.3 Foundation Models for Agents

* Multi-modal large models
* Vision-language-action models

### 6.4 Decision-Action Integration

Integrated perception-planning-execution improves robustness 

👉 这是“AI变成机器人”的关键章节

---

## 7. Reality Gap Layer — Sim-to-Real Adaptation

**Goal:** Make learned skills work in real world

### 7.1 World Models

* Predict environment dynamics
* Physical intuition 

### 7.2 Data & Training Strategies

* real-world finetuning
* domain randomization
* dataset scaling

### 7.3 Control & Transfer

* policy adaptation
* robustness validation

👉 这是落地能力（真正工程关键）

---

## 8. Challenges & Future Directions

### 8.1 Causal Reasoning

Agents rely on correlation, not causality 

### 8.2 Unified Evaluation

Need joint evaluation of planner + controller 

### 8.3 Security & Safety

LLM vulnerabilities → dangerous actions 

### 8.4 Scalability

Multi-agent & large environments 

---

## 9. Final Insight (Paper’s Real Thesis)

The paper argues:

> Embodied AI = Closed-loop system
> Body + Perception + Reasoning + Action + Reality Alignment

Not a model — but a **full stack intelligence pipeline**

---