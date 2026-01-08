# AutoNeuro Project Structure

AutoNeuro has been designed to be modular, to make using it as simple as possible.

```mermaid
graph TD

%% Top Level Entry Point
subgraph MAIN["Main Process"]
    A["User Config<br/>(AutoNeuro Configuration Settings)"]
    B["Master Run Loop<br/>(Real-Time Loop Process)"]
    A --> B

    C["Task Loader<br/>(Loads Selected Task to Presentation Child Process)"]
    B --> C

    D["Compute Metric<br/>(Computes Brain Metric per Task Block)"]
    E["Agent<br/>(Chooses Next Task based on Mapping)"]
    D --> E

    E --> B

    S["Utils<br/>(Logs program behaviour, saves results, handles errors)"]
    B --> S
end

%% Acquisition Process
subgraph ACQ["Acquisition Child Process"]
    F["Acquisition<br/>(Obtains Volumes from Scanner)"]
    G["Volume Preprocessing<br/>(Preprocess volumes from acquisition)"]
    F --> G
end

%% Presentation Process
subgraph PRES["Presentation Child Process"]
    H["Presentation<br/>(Stimulus Presenter, Window Renderer, Participant Response Logger)"]
end

%% Cross-process relationships
B --> F
G --> D

C --> H
H --> B

```

The tree above shows how the basic modules of the project interact. Here, we will give a basic overview of each module.  
For pointers to where you can edit the modules to run your own experiments, see [here](./Integrating_own_Experiment).

# Module Overview

| **Module** | **Codebase** | **Process** | **Description** |
|------------|-------------|-----------------|-----------------|
| **User Config** | `autoNeuro/core/config.py` | Main | User configuration settings for program. |
| **Master Run Loop** | `autoNeuro/core/main.py` | Main | Main Orchestrator of program. |
| **Task Loader** | `autoNeuro/core/task_loader.py` | Main | Loads chosen task from `tasks/` to send to presentation process. |
| **Metrics** | `autoNeuro/processing/metrics.py` | Main | Computes brain metric for given task block. |
| **Agent** | `autoNeuro/agent/agent.py` | Main | Chooses next task based on task space and brain metric mapping. |
| **Presentation** | `autoNeuro/presentation/presentation_manager.py` | Presentation | Presents the loaded task to the participant. |
| **Acquisition** | `autoNeuro/processing/acquisition.py` | Acquisition | Receives volumes from the scanner. |
| **Volume Processing** | `autoNeuro/processing/processing.py` | Acquisition | Applies preprocessing to received volumes and sends them to main process. |





# Module Specifics

## main

The `run_experiment.py`  script is the **entry point** into main.  
All operation is initialized in the `MainApplication` class, which coordinates:  

- Creation of the `ExperimentManager` for logging and file handling  
- Loading of the experiment `config`  
- Initialization of the `pipeline` (the real-time processing loop)  
- Handling of experiment lifecycle: **initialise → run → cleanup**

In essence, this is the **control tower** for the experiment — everything else runs under its supervision.

---

## config

The `core/config.py` file defines a single dataclass, `Config`, which stores and validates all **experiment-level parameters**.  

This includes, but is not limited to:

- Experiment duration and timing parameters  
- fMRI-specific parameters (e.g. TR, number of dummy TRs, mask threshold)  
- Online/offline mode selection  
- Bayesian optimisation and agent behaviour parameters  
- Port numbers for real-time acquisition  

It also automatically computes **derived parameters** (e.g. expected number of data points) and loads the **task space** from `tasks/task_space.json`.

For details on configuring your own experiment, see [Integrating_own_Experiment](./Integrating_own_Experiment).

---

## pipeline

The `core/pipeline.py` module contains the **Pipeline** class — the backbone of the real-time experiment loop.  
It runs continuously in its own process or thread, handling:  

- Connection to the scanner via `DataAcquisition`  
- Continuous reception of new data volumes  
- Real-time preprocessing through the `FMRIProcessor`
- Block-level control (task, rest) using the `BlockManager`  
- Computation of metrics via the `MetricsCalculator`
- Decision logic for selecting the next task (`TaskManager`)
- Presentation synchronisation via the `PersistentWindowManager`

It moves data through the system, updating experiment state, and ensuring real-time timing constraints are met.

---

## managers

The `managers/` package defines the **core controllers** that maintain experiment flow and timing consistency.

- **BlockManager** – Handles block lifecycle (burn-in, task, rest), accumulates data, and manages transitions.  
- **TaskManager** – Selects the next task based on agent rules (random, binary thresholding, or Bayesian optimisation).  
- **TimingManager** – Tracks experiment time, enforces block durations, and manages burn-in and recovery from timing deviations.

Together, these modules act as the **executive control system** for experiment scheduling and logic.

---

## processing

The `processing/` package contains all **data handling and computation** code.  

- **acquisition.py** – Establishes and manages data streams from the scanner or EEG system (via sockets or simulated data).  
- **processing.py** – Provides modality-specific processors (`FMRIProcessor`) to preprocess each data point.  
- **metrics.py** – Computes the metric that will be used to search the experiment space.

This layer forms the **real-time signal processing pipeline**, feeding metrics to the managers for adaptive control.

---

## presentation

The `presentation/` operates in its own thread, containing everything related to **stimulus presentation** - both audio and visual.

- **StimPresenter.py** – Handles task presentation, displaying stimuli or instructions.  
- **persistent_window_manager.py** – Maintains a continuously open visual window for low-latency updates and receives quit events.

This layer is responsible for **stimulus timing, feedback, and user interaction**, all of which is synchronised with the rest of the project.

---

## utils

The `utils/` package provides **supporting infrastructure** used by all other modules:

- **logging_utils.py** – Unified, hierarchical logging setup for all components  
- **error_handling.py** – Centralised error catching and recovery mechanisms  
- **experiment_manager.py** – Tracks experiment metadata, manages file organisation, and saves logs and results

These utilities ensure that all components communicate consistently and that the experiment remains recoverable and well-documented.

---

## data

The `data/` directory serves as the **runtime storage area** for the experiment.

- mask - holds the mask that will be used during preprocessing of in volumes.
- standardImage - holds the standard image that the mask is situated in. Used for registering the mask to the participant native space.

