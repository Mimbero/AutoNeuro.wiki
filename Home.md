<p align="center">
  <img src="https://github.com/Mimbero/AutoNeuro/blob/main/logo_wiki.png" alt="Wiki Logo" width="600">
</p>

# Welcome to the AutoNeuro wiki!
AutoNeuro is a system for real-time fMRI analysis, designed to connect directly to a scanner and process data as it’s acquired. The data is taken from the scanner in real time, and following analysis, is used by AutoNeuro to change the experiment that is being delivered to the participant.  

Because of this is, rather than making this a pip install that you you have to dig into Python system folders to edit, we've instead opted to give a tutorial here to show you what needs changing where, so that you can set up the system for your own experiment more quickly.

# 📚 Wiki Contents

This wiki is divided into four sections:

1.  [AutoNeuro Design](./AutoNeuro_Design)
> What AutoNeuro does at the most basic level - overview of how it interacts with the scanner and participant, and what it is used for.


2. [Project Structure](./Project_Structure)
> Specifics of the AutoNeuro folder hierarchy, key scripts, and how data flows through the system, where you can configure AutoNeuro settings. 


3. [Setting up Hardware for Real‐Time Image Throughput](./Setting-up-Hardware-for-Real‐Time-Image-Throughput)
> Step-by-step systems-level guide to replicating the real-time system used in our pilot study. Think scanner connection, experiment delivery. 


4. [Integrating Your Own Experiment](./Integrating_own_Experiment)
> How to adapt AutoNeuro to your own experimental design, including where to insert task logic.

# Contact Us

If you have any specific questions about implementing AutoNeuro for your own system, feel free to reach out to either of us:  
Oli Sherwood: oliver.sherwood@kcl.ac.uk  
David Haydock: d.haydock@ucl.ac.uk  
we'd be happy to help if we can!