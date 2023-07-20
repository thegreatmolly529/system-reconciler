# system-reconciler

A comprehensive framework designed for managing complex application lifecycles, runtime execution, data storage, and resource reconciliation across distributed systems.

## Overview

`system-reconciler` is a robust framework built in Go to manage the entire operational pipeline of applications. It provides the necessary components to monitor, control, and maintain the desired state of systems by reconciling current states with defined configurations. It handles everything from runtime execution and data persistence to sophisticated resource management and webhook handling.

## Features

*   **Application Lifecycle Management:** Controls the full lifecycle of applications, ensuring smooth transitions from deployment to runtime.
*   **Runtime Execution:** Manages the execution of application processes and runtime factories.
*   **Resource Reconciliation:** Core capability to compare desired system states with actual states, automatically taking corrective actions to maintain desired configuration.
*   **Data Persistence:** Integrated handlers for various data storage mechanisms, including SQLite device repositories and webhook stores.
*   **System Monitoring and Checks:** Includes mechanisms for continuous system checks, version verification, and conditional validation to ensure system integrity.
*   **Deployment Integration:** Supports templating for deployment artifacts (e.g., Helm templates).
*   **Codebase Analysis:** Tools for analyzing the codebase and managing repository operations.

## Architecture and Modules

The framework is structured around several core modules that interact to achieve system reconciliation:

*   **Reconciliation Engine:** The core logic (`app_reconciler.go`, `runner_full.go`) responsible for driving state changes.
*   **Runtime & Execution:** Modules for managing application execution and runtime factories (`runtime_factory.go`, `computeruse.go`).
*   **Data Management:** Handlers for storing critical system data, including database interactions and webhook storage (`db_handler.go`, `sqlite_device_repository.go`, `webhook_store_impl.go`).
*   **Configuration & Validation:** Components for defining system conditions, checking versions, and handling configuration templates (`conditions_validation.go`, `version_checker.go`, `helm_template.tmpl`).
*   **System Interaction:** Modules for managing external system states and resource checks (`checks.go`, `node_test.go`, `codebase_analysis.go`).

## Setup and Installation

### Prerequisites

*   Go (version 1.18+)

### Installation

1.  Clone the repository:
    ```bash
    git clone <repository-url>
    cd system-reconciler
    ```

2.  Initialize the Go module:
    ```bash
    go mod init system-reconciler
    ```

### Running Tests

The repository includes comprehensive unit and integration tests. Run the tests to ensure the framework functions correctly:

```bash
go test ./...
```

## Usage

The framework is designed to be integrated into larger CI/CD pipelines or operational environments. Initialization typically involves defining system configurations, setting up data repositories, and defining the desired state, which the reconciler then continuously works to enforce.