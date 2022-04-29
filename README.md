# prompt-orchestrator

A framework designed for sophisticated management of user prompt workflows, automated worker assignments, and non-blocking user interface (UI) state transitions, providing a scalable system for orchestrating complex, multi-step AI-driven operations.

## 🚀 Features

This orchestrator framework aims to bridge the gap between user requests, system workers, and real-time user experience. Key features include:

- **Workflow Management:** Persistence and control of detailed user prompt workflows using dedicated persistence layers (`workflow_persistence`).
- **Worker Assignment:** Mechanism for assigning complex tasks to appropriate workers, associating them with necessary assets and service bindings.
- **Core Prompt Handling:** Centralized services for prompt logic, container derivation, tool inference, and defining structured data formats.
- **Real-time UI Flow:** A non-blocking state management system optimized for fast, responsive user interaction during long-running processes.
- **Networking & Environment Integration:** Capabilities for network interrogation and shell environment detection, allowing workers deep operational visibility.
- **Declarative Setup:** Infrastructure definitions handled via Terraform modules.

## ⚙️ Setup and Installation

To set up and deploy the `prompt-orchestrator` system, follow these steps:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/jmorenoeoeo/prompt-orchestrator.git
   cd prompt-orchestrator
   ```

2. **Set up the Infrastructure (Terraform):**
   The repository includes configuration files for infrastructure management. Use these to provision the necessary backend services and environments:
   ```bash
   cd terraform/
   # Initialize Terraform:
   terraform init

   # Review the plan and apply the configuration:
   terraform plan
   terraform apply
   ```

3. **Configure Services:**
   Source code contains services designed for prompt management, system settings, and defining worker capabilities. Configuration details are located within the `src/` directory.

## ✨ Getting Started: Core Concepts

The framework relies on tightly integrated core modules that manage the flow of prompts, workers, and data.

### Workflow & Persistence

Workflows are defined, tracked, and persisted asynchronously, ensuring resilience during complex assignments. Utilize the workflow persistence layer to manage the state transition of your prompted tasks.

### Worker and Service Bindings

The system abstracts complex worker processes by managing the assignment of assets, necessary services, and network capabilities (e.g., `tcp_interrogation`, `shell_env_detection_capability`) to ensure workers can execute prompts effectively within their constraints.

### User Interface Flows

The state transitions are managed non-blockingly, providing a fluid experience even while prompt workflows are in progress. Components like the **Worker Upload Form** and **Prompt Modals** handle user input while ensuring the main application remains responsive thanks to operations handled by utility functions like `use_after_non_blocking_operations`.