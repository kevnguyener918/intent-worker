# intent-worker

Intent-based workflow orchestration and system testing framework for distributed agent execution.

Intent-worker is a sophisticated framework designed for orchestrating complex workflows, executing distributed agent commands, and facilitating robust system-level testing in a multi-tenant, distributed environment. It provides the necessary architecture for reliable agent management, command processing, state tracking, and comprehensive validation.

## ✨ Features

*   **Workflow Orchestration:** Manages and controls complex intent-based workflows utilizing structured YAML definitions (`github_actions_workflow.yaml`).
*   **Distributed Agent Execution:** Framework for dispatching commands across distributed agents via a networked client, ensuring coordinated execution.
*   **Agent Status Tracking:** Provides robust management of agent lifecycle, operational status, and state using core components.
*   **Core Command Intent:** Mechanism for defining, routing, and executing specific domain commands (e.g., pipeline deletion, team optimization tasks).
*   **Comprehensive System Testing:** Includes specialized testing capabilities for system lifecycle validation, cross-tenant isolation checks, and configuration validation.
*   **Configurable Operational Modes:** Supports specific configurations for operational modes and testing methodologies (e.g., `panicmode_config.yaml`).

## 🚀 Getting Started

This framework is primarily designed for distributed execution and system testing.

### Prerequisites

*   Node.js and npm/yarn
*   Docker (Implied by K8s resource management)
*   Kubernetes cluster access (Required for deploying the agent execution environment)

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/kevnguyener918/intent-worker.git
    cd intent-worker
    ```

2.  Setup dependencies:
    ```bash
    npm install
    ```

3.  Configure environment variables:
    Ensure your configuration is defined in `config.yaml` and `schema_env.ts`.

### Workflow Setup

The system utilizes workflow definitions and Kubernetes resources to define the intended execution environment.

*   **Kubernetes Configuration:** Utilize `k8s_resources.yaml` to define the necessary pods and distributed components.
*   **Workflow Automation:** Use `github_actions_workflow.yaml` to define pipelines that orchestrate agent interactions.

## 🛠️ Architecture Overview

The framework is structured around core functionalities:

### Core Logic (`src/`)

The core services handle the orchestration, agent state, and communication.

*   `src/core/agent_status.ts`: Manages the status and life cycle tracking of distributed agents.
*   `src/core/command_intent.ts`: Defines and processes the complex intentions and executes corresponding commands.
*   `src/core/pipelines_delete_command.ts`: Specific logic for handling operational commands such as pipeline deletions.
*   `src/core/sequence_dispatch_model.ts`: Implements the mechanism for sequencing and dispatching tasks across the distributed agent system.
*   `src/use/editor.ts`, `src/utils/*`: Utility functions for logging, UI prompt building, API exposure, and general helper methods.

### Distributed Management and Communication

*   `src/network/client.ts`: The client layer for communication with distributed agents.
*   `src/api/api_service.ts`: Provides the interface for internal and external API interactions.

### Testing Suite (`tests/`)

The robust testing framework ensures the integrity and operational safety of the system.

*   **System Lifecycle Testing:** Validate the end-to-end execution flow and state transitions (`tests/system_lifecycle_golden_tests.ts`).
*   **Isolation Checks:** Validate that operations in a multi-tenant environment maintain strict cross-tenant isolation (`tests/cross_tenant_isolation_test.ts`).
*   **Command Integrity:** Verify the successful and intentional execution of agent commands (`tests/test_mnda_bug.ts`).
*   **Configuration Validation:** Test related system configurations, including Terraform naming conventions (`tests/cloudformation_naming_test.ts`).

## ⚙️ Configuration

System operational parameters are managed through structured configuration files:

*   **`config.yaml`**: General application and agent settings.
*   **`panicmode_config.yaml`**: Configuration related to error handling and failure modes.
*   **`schema_env.ts`**: Schema definition for runtime environment variables.

## 🤝 Contributing

Contributions are welcome! Please feel free to fork the repository and submit pull requests with improvements, bug fixes, or new features for the agent orchestration and testing framework.