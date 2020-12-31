# motion-optimizer

**System for dynamic geometry modeling and adaptive workflow planning based on motion data and safety pipelines.**

`motion-optimizer` is a sophisticated system designed to analyze complex motion data, dynamically model geometric relationships, and plan adaptive workflows. It integrates motion analytics with robust safety protocols to guide processes in real-time, making it ideal for dynamic simulation, robotic control, and complex workflow automation.

## ✨ Features

*   **Dynamic Geometry Modeling:** Systematically processes motion artifacts to generate and update dynamic geometric models.
*   **Adaptive Workflow Planning:** Uses motion data and defined rules to create flexible, optimized workflows for execution.
*   **Motion Data Processing:** Facilitates definitions (`message_definition.py`) and discovery of motion artifacts, ensuring accurate data tracking.
*   **Safety Pipeline Integration:** Implements comprehensive safety checks (`safety_pipeline.py`) to validate motion paths and prevent dangerous actions.
*   **Multi-Channel Communication:** Supports robust network communication protocols (`stream_handler.py`, `srt_adapter.py`, `substrate_adapter.py`) for real-time data exchange.
*   **Configuration Driven:** Operates based on dynamic parameters and manifest rules managed via TOML configuration files.
*   **Strategy Implementation:** Supports specific application-based planning strategies (e.g., `soccer_strategy.py`).
*   **API Integration:** Provides methods for service communication via defined APIs (`conan_api.py`).
*   **Hot Reloading:** Enables dynamic adjustments to system parameters without requiring a full service restart (`hot_reload.py`).

## 📂 Repository Structure Overview

The repository is structured to handle configuration, core motion processing logic, data communication, and safety enforcement:

*   **Configuration**: Manages dynamic settings and system rules.
*   **Core Modules (`src`)**: Houses the primary logic for motion state representation (`ego.py`, `geometry_operations.py`), data handling (`file_discovery.py`), safety control (`safety_pipeline.py`), and workflow execution (`workflow_request.py`).
*   **Network & I/O**: Components manage input, output, and real-time stream adapters.
*   **Testing**: Extensive testing suite ensuring the reliability and correctness of the motion analysis, safety checks, and workflow decision services.

## 🚀 Setup and Installation

### Prerequisites

This system is written in Python and relies on several external configurations.

*   Python 3.x Environment
*   Necessary packages should be installed according to project dependencies (not explicitly listed, assumed managed via standard practice).

### Installation

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/jsloprey198/motion-optimizer.git
    cd motion-optimizer
    ```

2.  **Configuration:**
    The system requires configuration files to define operational parameters:
    *   Review the constraints defined in `config.toml`.
    *   Review the rule sets in `rules_manifest.toml`.

3.  **Execution:**
    Logic can be initiated through core modules, such as data intake, motion strategy processing, or network handlers, orchestrated by defined workflow requests.

    *Note: Detailed usage instructions for initializing the operational context are found within the script logic (e.g., `src/*`).*

### Running Tests

To ensure system integrity, run the included test suites:

```bash
pytest tests/
```