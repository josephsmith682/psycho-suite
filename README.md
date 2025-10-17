# psycho-suite

A comprehensive toolset for analyzing system components, validating agent logic, and testing cognitive and memory processing structures.

The Psycho-Suite provides a highly structured framework for simulating and evaluating complex cognitive and systemic behaviors. It allows users to analyze system components using deep retrieval methods, validate agent decision-making processes, and test the robustness of memory and awareness structures within a controlled environment.

## Features

*   **Cognitive Validation:** Tools for validating the internal logic, self-assessment abilities, and creative reasoning derived from agents.
*   **Memory System Testing:** Comprehensive modules for testing cognitive and recall processing structures using advanced retrieval methods (FM Retrieval) and working memory tests.
*   **System Component Analysis:** Frameworks for analyzing relationships between system components, utilizing Neighborhood Components Analysis algorithms.
*   **Agent Logic Validation:** Mechanisms to test the logic and behavioral patterns of simulated agents, ensuring coherent and predictable outputs based on defined rules.
*   **Deep Data Handling:** Secure processing of structured data inputs (inventory, specifications) and complex operational configurations.
*   **CLI Interface:** A streamlined command-line interface for interacting with core analysis modules and running predefined tests.
*   **Back-end Integration:** Core operational backend for managing data flows and communication (CXL backend integration).

## Setup

This toolset is built using Python and utilizes a structured module architecture to manage core processing, analysis, and specialized agents.

### Prerequisites

*   Python 3.x

### Installation

Clone the repository and set up your environment:

```bash
git clone https://github.com/josephsmith682/psycho-suite.git
cd psycho-suite

# Note: Actual installation steps (like pip install requirements.txt) would depend on the
# contents of a requirements file, which is omitted for focus on functionality description.
# Ensure dependencies necessary for agent and data processing frameworks are installed.
```

### Running Tests and Analysis

The psycho-suite includes specific testing modules to validate core functionality, including tests for power management, memory structures, coordinate mapping, and model prediction.

To run specific test suites:

```bash
# Example: Run tests for ball motion simulations
python tests/test_ball_motion.py

# Example: Run core memory validation tests
python tests/working_memory_tests.py

# Run the central command line interface
python src/cli/cli_command.py [command]
```

Core operation relies on providing configuration data (found in `data/data_or_config.json` and `inventory_facets_response.json`) to initiate deep system and cognitive analysis using the modules located in the `src/core/` directory.