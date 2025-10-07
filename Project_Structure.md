# AutoNeuro Project Structure

AutoNeuro has been designed to be modular, to make using it as simple as possible.

```mermaid
graph TD

%% Top Level Entry Point
A["core/main.py<br>(Entry point)"] --> B["MainApplication"]

%% Core Components
B --> C["core/config.py<br>(Configuration)"]
B --> D["core/pipeline.py<br>(Pipeline Orchestrator)"]

%% Subsystems under Pipeline
D --> E["managers/<br>(Block, Task, Timing Managers)"]
D --> F["processing/<br>(Acquisition, Processing, Metrics)"]
D --> G["presentation/<br>(StimPresenter, Window Manager)"]
D --> H["utils/<br>(Logging, Errors, ExperimentManager)"]

%% Resources
C --> I["tasks/<br>(Task Space Definitions)"]

%% Outputs
H --> J["data/<br>(Logs, Results, Temp Files)"]

```

The tree above shows how the basic modules of the project interact. Here, we will give a basic overview of each module.  
For pointers to where you can edit the modules to run your own experiments, see [here](./Integrating_own_Experiment).

| **Layer** | **Modules** | **Description** |
|------------|-------------|-----------------|
| **Entry Point** | `core/main.py` | Launches the experiment and initialises the main appliccation. |
| **Core** | `core/config.py` | User configuration of experiment design and important parameters. |
| **Core** | `core/pipeline.py` | Handles the main real-time loop in a separated thread. |
| **Managers** | `managers/` | Control structure, timing, and task selection (i.e., Bayesian Optimiser). |
| **Processing** | `processing/` | Data acquisition, preprocessing, and metric computation. |
| **Presentation** | `presentation/` | Handles visual and audio presentations to the participant interface. |
| **Utilities** | `utils/` | Logging, error handling, and experiment management. |
| **Resources** | `tasks/` | Contains task-space definitions and stimuli. |
| **Outputs** | `data/` | Stores runtime logs, results, and temporary files, and data for offline testing. |

