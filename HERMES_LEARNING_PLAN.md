# Hermes Learning Plan

This plan outlines the steps to master the Hermes Agent and Hermes Desktop ecosystem, moving from basic installation to advanced orchestration and integration.

## 🟢 Phase 1: Foundations (Installation & Setup)
**Goal:** Get Hermes running and connected to a brain.
- [ ] **Installation**
    - [ ] Install Hermes Desktop (Recommended for macOS/Windows).
    - [ ] Alternative: Install via CLI (`curl` for Unix or PowerShell for Windows).
- [ ] **Initial Configuration**
    - [ ] Run `hermes setup` to initialize the environment.
    - [ ] Connect a model provider:
        - [ ] Use Nous Portal for broad access.
        - [ ] Local Setup via `hermes model` (Recommended: Provider: `Ollama`, Model: `gemma4:31b-cloud`).
- [ ] **Verification**
    - [ ] Run `hermes doctor` to ensure all dependencies (Python, Node.js, etc.) are correctly installed.

## 🔵 Phase 2: Core Interaction
**Goal:** Become comfortable with the different ways to communicate with the agent.
- [ ] **Desktop Experience**
    - [ ] Explore the GUI chat interface.
    - [ ] Use the side-by-side Project File Browser.
    - [ ] Manage settings and API keys through the GUI.
- [ ] **Terminal Experience**
    - [ ] Start a basic chat session with `hermes`.
    - [ ] Master the TUI (Terminal User Interface) with `hermes --tui`.
    - [ ] Learn to resume previous sessions with `hermes --continue`.
- [ ] **Basic Commands**
    - [ ] Use `/model` to switch LLMs on the fly.
    - [ ] Use `/tools` to see what the agent can currently do.
    - [ ] Use `/personality` to change the agent's tone and behavior.

## 🟡 Phase 3: Power User Workflows
**Goal:** Leverage Hermes for actual software engineering and system tasks.
- [ ] **System Interaction**
    - [ ] Practice asking Hermes to execute shell commands (e.g., "Find all logs in /var/log").
    - [ ] Observe how Hermes handles tool activity and permissions.
- [ ] **Project Management**
    - [ ] Use the agent to analyze a local codebase using the file browser.
    - [ ] Implement a small feature or fix a bug guided by the agent.

## 🟠 Phase 4: Extensibility & Skills
**Goal:** Expand the agent's capabilities using the Skills Hub.
- [ ] **Skills Discovery**
    - [ ] Browse available skills via `hermes skills browse`.
    - [ ] Install a useful skill using `hermes skills install [skill-slug]`.
- [ ] **Customization**
    - [ ] Understand how skills function as reusable workflows.
    - [ ] (Optional) Explore creating custom skills or modifying existing ones.

## 🔴 Phase 5: Ecosystem Integration
**Goal:** Move the agent beyond the local machine.
- [ ] **Messaging Gateways**
    - [ ] Set up a gateway for Telegram, Discord, or Slack via `hermes gateway setup`.
    - [ ] Start the gateway with `hermes gateway start`.
    - [ ] Interact with your local agent from a remote device.

## 🛠️ Phase 6: Maintenance & Mastery
**Goal:** Keep the system healthy and optimized.
- [ ] **Updates**
    - [ ] Keep the agent current with `hermes update`.
- [ ] **Debugging**
    - [ ] Use `hermes doctor` to resolve environment issues.
    - [ ] Experiment with different model providers to compare performance and latency.
