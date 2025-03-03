# service-fabric

A comprehensive orchestration layer built for data streaming, system resource management, and robust transactional service testing.

Service Fabric provides the unified architecture necessary to manage complex data flows, monitor system resources, and ensure the resilience and correctness of deployed services through a highly structured and testable framework. It acts as an orchestration backbone connecting data sources, processing pipelines, service interfaces, and necessary operational monitoring tools.

## Features

*   **Data Streaming and Processing:** Facilitates real-time data pipelines using dedicated stream processing components (`stream_processor.py`, `data_retrieval_script.py`).
*   **System Resource Management:** Integrates with system execution logic (e.g., QVM re-execution `kvm_reexec.py`) and monitors behavioral health for operational stability (`behavioral_health_monitor.py`).
*   **Service Orchestration:** Provides tools for managing and tracking service relationships, dependencies, and execution plans through data schemas (`dependency_schema.json`, `project_data.json`).
*   **Transactional Service Testing:** Includes extensive testing infrastructure for core logic, APIs, and service recovery mechanisms, ensuring reliability across all orchestrated processes.
*   **Module Architecture:** Comprises services for API exposure (`gdb_api.py`), CLI tools (`hf_cli.py`, `cli_testing.py`), configuration handling (`config_writer.py`), and complex data manipulation (e.g., `glyph_corpus_builder.py`, embedding services).
*   **Modular Structure:** Organized around core modules for environment setup (`docker_compose.json`), type definition (`internal_types.py`), and utility functions.

## Setup Instructions

### Prerequisites

Ensure you have Python and Docker installed on your system.

### Installation

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/thedungeater129/service-fabric.git
    cd service-fabric
    ```

2.  **Environment Setup:**
    Use `docker_compose.json` to spin up the foundational services required for the service fabric environment.
    ```bash
    docker-compose up -d
    ```

3.  **Dependency Management:**
    Install required Python dependencies. Depending on the specific testing or service modules intended, ensure necessary packages are installed (details handled within environment setup scripts or dependencies definitions).

### Running Services

For production orchestration and execution, configure environment variables and ensure all dependencies specified in `dependency_schema.json` are fulfilled before initiating the main data streaming and service runtime.

## Core Components

The Service Fabric repository encompasses key architectural elements designed to facilitate orchestration:

*   **Data Flows:** Manages the routing and processing of input data via `stream_processor.py`.
*   **Service Backing:** Contains modules for specific service functionality, such as order management (`order_service.py`) and data retrieval protocols (`data_retrieval_script.py`).
*   **Monitoring & Health:** The `behavioral_health_monitor.py` module constantly assesses the operational state of the system components, ensuring uptime and resource equilibrium.
*   **Interface Layer:** Provides API access (`gdb_api.py`) and command-line interface capabilities (`hf_cli.py`, `cli_testing.py`) for interacting with and validating the orchestration environment.