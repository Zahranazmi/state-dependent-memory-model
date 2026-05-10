# State-Dependent Memory Model

Computational modeling of astrocyte-inspired plasticity gating and context-dependent memory dynamics using simplified neuron–glia learning systems.

---

## Project Overview

This repository contains a simplified computational modeling framework for studying how modulatory neuron–glia-inspired mechanisms can influence learning dynamics, context-dependent plasticity, and state-dependent memory behavior.

The project uses phenomenological neuron and plasticity models rather than detailed biophysical simulations. The primary goal is to investigate computational principles of modulation and plasticity gating in simplified neural systems.

The repository progressively builds from spike-based encoding and synaptic plasticity toward context-dependent learning and simplified state-dependent recall analysis.

## Scientific Scope and Modeling Philosophy

The models in this repository are intentionally simplified and phenomenological. They are designed to study computational principles of modulation, plasticity gating, and state-dependent learning rather than to reproduce full biological realism.

The neuron models, synaptic dynamics, and astrocyte-inspired modulatory mechanisms are simplified abstractions intended to isolate specific computational ideas.

In particular, the astrocyte-related variables in this repository should not be interpreted as realistic models of astrocyte physiology, calcium biophysics, gliotransmitter release, or tripartite synapse dynamics.

Instead, the repository focuses on how slow modulatory state variables can influence learning dynamics, synaptic plasticity, and simplified memory behavior in computational systems.

---

## Repository Structure

### 01 — Poisson Image Encoding
Introduces spike-based image encoding using Poisson spike generation from grayscale image intensity.

### 02 — Two-Neuron STDP Learning
Builds a minimal feedforward spiking system with timing-dependent synaptic plasticity.

### 03 — Astrocyte-Gated Plasticity
Introduces astrocyte-inspired modulatory gating of synaptic updates using simplified calcium-like activity variables.

### 04 — Context-Dependent Memory Training
Explores how modulatory state variables influence learning trajectories under different contextual conditions.

### 05 — State-Dependent Recall Analysis
Examines simplified state-dependent recall behavior under matched and mismatched modulatory conditions.

### 06 — Reconstruction and Metrics
Analyzes reconstruction quality, discrimination behavior, and simplified memory-related metrics.

---

## Development Context

This repository was developed during thesis preparation and self-study in computational neuroscience and neuron–glia interaction modeling.

The project progressively evolved from foundational neuron modeling and STDP simulations toward simplified modulatory plasticity systems and context-dependent learning models.

The current repository represents a curated and research-oriented public version of those modeling experiments.

---

## What This Repository Demonstrates

This repository demonstrates:
- spike-based image encoding,
- simplified spiking neuron dynamics,
- STDP-based synaptic plasticity,
- astrocyte-inspired modulation of learning,
- context-dependent plasticity dynamics,
- simplified state-dependent recall behavior,
- reconstruction-based memory analysis,
- and interpretation of modulation-driven learning systems.

The repository also emphasizes scientific interpretation, modeling limitations, and careful distinction between phenomenological computational models and biological realism.

---

## How to Run

Install required packages:

```bash
pip install -r requirements.txt
```