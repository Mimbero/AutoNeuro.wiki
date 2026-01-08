# General Design

Any prospective users of AutoNeuro need to understand that there are three main means by which they can modify the system to investigate their own hypotheses:
1. the task space
> - The task space is what it is that the user wants to search across in the closed loop system. It is made up by a user defined number of dimensions along which aspects of the possible task presented to the user can vary.
2. the metric to maximise or minimise
> - What brain measure it is that the user wants to search the task space with, so they can find where in the given search space the metric is at its maximum or minimum.
3. The parameters of the system to allow an effective search of the space with the given metric.
> - hyper-parameters that tune the interaction between the search space and the metric.  

## Worked Example

In our basic example, lets say that we are interested in how participants respond to different stimulus types of different n-back tasks, and want to see to what extent the stimulus types effect connectivity in the visual cortex. We want to find the maximal connectivity across these tasks.
1. our search space is two-dimensional.
- One axis of the space indicates the set of stimulus types that can be presented (say, auditory, visual images, auditory and visual images, and movies)
- The second axis is task difficulty (so n-backs 1, 2, etc).

2. Since we are interested in visual cortex connectivity, we define some visual cortex mask, compute a functional connectivity (FC) matrix in the mask, and compute the mean. This is our target metric.

## Moving through the closed loop

With our example experiment laid out, we can follow through the design to understand how it works.

<img width="652" height="363" alt="Screenshot 2025-10-07 at 08 50 41" src="https://github.com/user-attachments/assets/3cbae77c-933f-4b9b-8e8d-1335674756e4" />  

- We begin in the "search space". From our set of possible tasks, an initial task is chosen by the user, or can be chosen randomly.  
- Upon starting scanning, the participant is presented with the chosen task.  
- As they are participating in the task, volumes are subject to real time reconstruction, and fed into AutoNeuro. For each new volume, the visual mask is applied, and our "metric" of mean FC in visual cortex is computed across the whole task.  
- Following completion of a single task, this summary metric is fed to the "agent". In our case this is the Gaussian Process Regressor.
- The metric taken from the task is now associated with the location in the task space that was sampled. The mapping of brain metric to task space is what the agent uses to select where next in the space to sample, based on uncertainty regarding said mapping.
> - The optimiser will choose the next place to sample based on its hyper-parameters and based on uncertainty regarding the mapping.  
- As this loop continues, the agent will search the task space until a manifold of metric values is mapped onto the search space. This effectively provides the user with an overview, across the task space, of how exactly the given metric varies. 

## Task Selection Structure

The task structure is built to run in blocks. Each block is a different type of task from the task space (see [here](https://github.com/Mimbero/AutoNeuro/wiki/Integrating_own_Experiment#task_spacejson) for more info on making a task space), with each task type being selected by the Bayesian Optimiser based on the [search metric](https://github.com/Mimbero/AutoNeuro/wiki/Integrating_own_Experiment#search-metric) used.  
  

![task_selection(1)](https://github.com/user-attachments/assets/0636bbcc-b3bb-471d-bc90-3b16d796d43c)


The animation shown above is using dummy data, but should make the task selection process more clear. The task space has a discrete number of task types (top left). For each task block presented to the participant (bottom), the summary metric is taken from the participant's brain. This metric is taken in by the Bayesian Optimiser (top right) and used to inform the choice of next task to sample. That task is then presented to the participant, and the process repeats, thereby closing the loop.

