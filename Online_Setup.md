# Hardware set-up for fMRI online operation

Whilst we cannot provide direct assistance with your specific fMRI hardware set-up in this walk-through, we can provide how our own hardware is set-up to operate, which you can hopefully use yourself as a guide.

## Hardware Requirements

In our set-up, we use 3 different machines:

1. The fMRI scanner (*who'd have thought!*)
2. The standard stimulus PC, normally used for regular experiment presentation to participants.
3. An intermediate reconstruction PC that uses [Gadgetron](https://gadgetron.readthedocs.io/en/latest/) for throughput.

## Component Set-up

1. fMRI Scanner  
- In order to have fast, real time reconstruction, we used an iterative (rather than conventional single-shot Fourier) reconstruction framework for scanning.
> Slices are reconstructed when k-space lines arrive, rather than waiting for the whole volume to be acquired.  
- This way, each slice can be pushed to AutoNeuro through the intermediate PC, so the analysis pipeline isn't given a lot of data at once. This flattens out data throughput, making things smoother and faster.

2. Stimulus PC
- The AutoNeuro program is installed and run on any usual stimulus PC that conventional experiments are run from to present tasks to the participant.
> This means the given PC needs to have a presentation projector or screen to the participant in the scanner, and/or audio presentation, and/or participant button response interaction.

- The difference in operating AutoNeuro here is connection via a port to an intermediate PC, which feeds the captured slices from the scanner, into the stimulus PC and therefore into AutoNeuro.

3. Intermediate Gadgetron PC
The intermediate reconstruction PC serves as a bridge between the MRI scanner and the AutoNeuro stimulus PC. It receives raw data from the scanner, reconstructs images in real time using Gadgetron, and streams the reconstructed slices onward to AutoNeuro.

This PC will need:

- Install [Gadgetron](https://gadgetron.readthedocs.io/en/latest/index.html)
- Follow the official installation instructions
- Will need:
> - Linux System (Ubuntu recommended)
> - CMake, Boost, ACE and ISMRMRD libraries
- Build Gadgetron

## Network Setup 
- Connect the Gadgetron PC to both the scanner network and the stimulus PC network.
- All connections are made via ethernet (TCP/IP).
- Configure firewall or routing so that:
1. the scanner can send data to the Gadgetron' PCs IP port
2. the AutoNeuro PC can connect to the Gadgetron PC via an open port (port number defined in the core/config.py file)/

## Gadgetron Configuration
Gadgetron uses XML configuration files to define the reconstruction chain (the set of “Gadgets” used).
For EPI, this typically includes:

- AcquisitionAccumulateTriggerGadget (collect incoming slices)
- EPIReconGadget or your own iterative reconstruction Gadget
- ImageFinishGadget (finalise image and send it out)

These XML configs are located in /usr/local/share/gadgetron/config/.
We have provided the gadgetron config we use in our experiments at /gadgetron_config, but yours may have to differ depending on your set-up.

When the scanner sends data, it can specify which configuration to use, or you can set a default in Gadgetron’s gadgetron.xml.

AutoNeuro's acquisition module (`processing/acquisition.py`) connects to gadgetron as a client. It takes slices in until it has the expected number of slices for a volume, and pushes them as a whole volume through the processing pipeline, which then lead to the change in task, closing the loop.

# Summary
```
+-------------------------------------------------------------+
|                       fMRI Scanner                          |
|-------------------------------------------------------------|
| - Acquires EPI raw data per slice                           |
| - Sends raw data via TCP/IP                                 |
| - Destination: Gadgetron PC at your specified port          |
+-------------------------------------------------------------+
                              │
                              │   Ethernet (TCP/IP)
                              ▼
+-------------------------------------------------------------+
|                   Intermediate Gadgetron PC                 |
|-------------------------------------------------------------|
| - Runs Gadgetron server (listes on port sent to by scanner  |
| - Reconstructs slices for input to AutoNeuro                |
| - Optional GPU acceleration for faster throughput           |
| - Streams reconstructed slices to AutoNeuro PC              |
+-------------------------------------------------------------+
                              │
                              │   Ethernet (TCP/IP)
                              ▼
+-------------------------------------------------------------+
|                      AutoNeuro Stimulus PC                  |
|-------------------------------------------------------------|
| - Receives reconstructed slices                             |
| - Runs real-time preprocessing and analysis                 |
| - Drives stimulus presentation                              |
| - Provides adaptive feedback to particiant                  |
+-------------------------------------------------------------+
```

In the end, you can design the specifics of the throughput however you want, so long as the slices come into AutoNeuro one at a time, in a format that it can read. Our set-up has them immediately given as 2D matrices, which are fed in at `processing/acquistion.DataAcquisition._handle_online_fmri` until a whole volume is obtained.
