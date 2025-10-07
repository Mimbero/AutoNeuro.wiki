%%-----------------------------------------
%% AUTOMATIC NEUROSCIENTIST PROJECT STRUCTURE
%%-----------------------------------------
```mermaid
graph TD

%% Top Level
A["🏁 core/main.py<br><sub>(Entry point)</sub>"] --> B["MainApplication"]
B --> C["core/config.py<br><sub>(Config)</sub>"]
B --> D["core/pipeline.py<br><sub>(Pipeline)</sub>"]

%% Core
C -->|Provides| D
D -->|Uses| M1["managers/block_manager.py"]
D -->|Uses| M2["managers/task_manager.py"]
D -->|Uses| M3["managers/timing_manager.py"]
D -->|Uses| P1["processing/acquisition.py"]
D -->|Uses| P2["processing/processing.py<br><sub>(FMRIProcessor / EEGProcessor)</sub>"]
D -->|Uses| P3["processing/metrics.py"]
D -->|Uses| PR1["presentation/persistent_window_manager.py"]
D -->|Uses| U1["utils/error_handling.py"]
D -->|Uses| U2["utils/logging_utils.py"]
D -->|Uses| U3["utils/experiment_manager.py"]

%% Presentation subsystem
PR1 --> PR2["presentation/StimPresenter.py"]

%% Processing layer
P2 --> P1
P3 --> D

%% Managers connections
M1 --> M2
M1 --> M3

%% Task space & data
T1["tasks/task_space_3d.json<br><sub>(Task definitions)</sub>"] --> C
D --> T1

%% Outputs
U3 --> O1["data/logs/"]
U3 --> O2["data/results/"]
U3 --> O3["data/temp/"]

%% Styling
classDef core fill:#b3e5fc,stroke:#0288d1,color:#000,stroke-width:1px;
classDef manager fill:#fff9c4,stroke:#fbc02d,color:#000,stroke-width:1px;
classDef processing fill:#c8e6c9,stroke:#388e3c,color:#000,stroke-width:1px;
classDef presentation fill:#f8bbd0,stroke:#c2185b,color:#000,stroke-width:1px;
classDef utils fill:#d7ccc8,stroke:#5d4037,color:#000,stroke-width:1px;
classDef tasks fill:#eeeeee,stroke:#616161,color:#000,stroke-width:1px;
classDef output fill:#e1bee7,stroke:#6a1b9a,color:#000,stroke-width:1px;

class A,B core;
class C,D core;
class M1,M2,M3 manager;
class P1,P2,P3 processing;
class PR1,PR2 presentation;
class U1,U2,U3 utils;
class T1 tasks;
class O1,O2,O3 output;
```