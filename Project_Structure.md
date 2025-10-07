%%-----------------------------------------  
%% AUTOMATIC NEUROSCIENTIST PROJECT STRUCTURE   
%%-----------------------------------------
```mermaid
graph TD

%% Top Level Entry Point
A["main/realtime_main.py<br>(Entry point)"] --> B["MainApplication"]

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