# 🚀 Hermes Learning Lab

A structured environment and documentation hub for mastering the [Hermes Agent](https://hermes-agent.nousresearch.com/) and [Hermes Desktop](https://hermes-agent.nousresearch.com/desktop) ecosystem.

## 🎯 Purpose

This repository serves as a personal learning lab to track the journey from initial installation to advanced orchestration using the Hermes AI ecosystem. It focuses on leveraging local LLMs (via Ollama) and integrating a suite of AI-driven software engineering tools into a productive workflow.

## 🗺️ Project Structure

- `HERMES_LEARNING_PLAN.md`: The core roadmap of this lab, detailing a 6-phase progression from foundations to ecosystem integration.
- `.agents/`: Local agent configurations and state.
- `skills-lock.json`: Version locking for installed Hermes skills.

## 🛤️ Learning Path

The progression of this lab is defined in the [Learning Plan](./HERMES_LEARNING_PLAN.md). 

**Current Focus:**
- [x] Environment Setup
- [x] Local Model Configuration (`Ollama` $\rightarrow$ `gemma4:31b-cloud`)
- [ ] Core Interaction Mastery
- [ ] Power User Workflows
- [ ] Skill Extension
- [ ] Gateway Integration

## ⚙️ Local Configuration

This lab is optimized for a local-first AI approach. The recommended setup used in this repository is:

- **Provider:** `Ollama`
- **Model:** `gemma4:31b-cloud`
- **Interface:** Hermes Desktop & TUI

To replicate this setup, run:
```bash
hermes model
# Select Ollama -> enter 'gemma4:31b-cloud'
```

## 📚 Resources

- [Hermes Agent Official Docs](https://hermes-agent.nousresearch.com/docs)
- [Nous Research GitHub](https://github.com/NousResearch/hermes-agent)
- [Ollama](https://ollama.com/)

---
*Created as part of a focused study on AI agents and software engineering automation.*
