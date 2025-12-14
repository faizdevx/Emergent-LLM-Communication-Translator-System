# ELCTS  
**Emergent LLM Communication & Translation System**

## Motivation

AI models do not actually think in English.

English is only the interface used to communicate with humans. Internally, neural systems rely on compressed, abstract representations that are faster, denser, and often impossible for humans to interpret directly.

This is not a new claim. Research has shown for years that:

- Neural agents invent their own communication protocols when collaborating  
- These protocols are optimized for task success, not human readability  
- Over time, agents naturally drift away from human language  

**ELCTS exists to observe this drift and attempt to translate it back into human language.**

---

## Core Idea (Research Grounding)

ELCTS is built on three well-established findings from prior research in emergent communication.

### 1. Agents develop internal “languages” that are not human-readable

Research such as *Translating Neuralese* (Andreas et al., 2017) showed that agents communicate using internal codes where meaning is defined by the actions a message produces, not by words themselves.

This implies that:

- Internal agent messages are not broken English  
- Literal word-to-word translation does not work  
- Meaning must be preserved through behavior, not syntax  

ELCTS directly adopts this perspective.

---

### 2. Translation emerges naturally when cooperation is required

Studies such as *Emergent Translation in Multi-Agent Communication* (Lee et al., 2017) demonstrated that:

- Agents with different internal representations invent translation-like behaviors  
- This happens without supervision  
- Translation emerges as a side-effect of cooperation  

ELCTS recreates this setting using modern LLM-based agents instead of simplified toy models.

---

### 3. Human language is not the natural format for neural communication

Recent work including *Why do AI agents communicate in human language?* (2025) argues that:

- Human language is structurally mismatched to neural representations  
- Forcing agents to remain in English can reduce efficiency  
- Compression and abstraction are expected outcomes  

This directly motivates ELCTS’s focus on compressed internal communication protocols.

---

## What ELCTS Does

ELCTS builds a system where:

- Multiple LLM agents collaborate on a shared task  
- Communication begins in natural language  
- Messages gradually become shorter, denser, and more abstract  
- A separate translator model attempts to map internal messages back to human language  

This allows humans to observe:

- How communication drifts over time  
- What information becomes compressed  
- Whether semantic meaning can still be recovered  

The system design is inspired by:

- *Multi-Agent Communication Meets Natural Language* (Lazaridou et al., 2020)  
- *Unsupervised Translation of Emergent Communication* (Levy et al., 2025)  

---

## Why This Project Matters

Most existing work on emergent communication:

- Evaluates behavior using abstract metrics  
- Hides agent protocols inside embeddings and plots  
- Prioritizes algorithmic performance over human interpretability  

ELCTS focuses on a different goal:

**Making emergent communication visible and interpretable to humans.**

This aligns with open concerns raised in:

- *Emergent Multi-Agent Communication in the Deep Learning Era* (Lazaridou & Baroni, 2020)  
- *Emergent Language-Based Coordination in Deep Multi-Agent Systems* (Baroni et al., 2022)  

---

## What ELCTS Is Not

To avoid confusion:

- ❌ Not a chatbot  
- ❌ Not a translation app  
- ❌ Not a new LLM architecture  
- ❌ Not claiming to solve emergent language  

ELCTS is:

- A system-level demonstration  
- A research exploration  
- A human-facing translation attempt  

Think of it as a microscope, not a cure.

---

## Research Question

ELCTS is built around one central question supported by prior research:

**When AI agents invent their own internal communication protocols, can humans translate and understand those protocols without supervision?**

This question connects directly to:

- *Translating Neuralese* (Andreas et al., 2017)  
- Emergent translation in multi-agent systems (2017–2025)  
- Recent critiques of human-language-centered AI design  

---

## Academic Positioning

ELCTS does not introduce a new theoretical model.

Instead, it contributes by:

- Integrating ideas from multiple research threads  
- Demonstrating emergent communication live  
- Providing a translation layer for human inspection  

This places ELCTS at the intersection of:

- Emergent communication research  
- Multi-agent systems  
- Interpretability and alignment  
- Modern LLM-based agents  

---

## One-Sentence Summary

ELCTS explores how collaborating AI agents naturally develop compressed internal communication protocols and investigates whether these protocols can be translated back into human-interpretable language, building on prior work in emergent communication and Neuralese translation.

---

## Key References

- Andreas et al., 2017 – *Translating Neuralese*  
- Lee et al., 2017 – *Emergent Translation in Multi-Agent Communication*  
- Lazaridou et al., 2020 – *Multi-Agent Communication Meets Natural Language*  
- Lazaridou & Baroni, 2020 – *Emergent Multi-Agent Communication in the Deep Learning Era*  
- Levy et al., 2025 – *Unsupervised Translation of Emergent Communication*  
- Peters et al., 2025 – *Emergent Language: A Survey and Taxonomy*  
