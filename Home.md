# Overview:
The project was built using the [EmonPi](https://openenergymonitor.com/emonpi-3/) open-source energy monitor to enable scalable disaggregation research. The experimental setup was built using a power strip as a proof of concept for a single phase of a residential house. By building this atop an extensible open-source project, we hope to share this work with the energy disaggregation community.

# TECHIN 514: Hardware/Software Lab 1:
Over the course of one quarter, students built prototypes that mixed hardware (e.g. embedded systems and sensors) and software (data collection) to be used in machine learning (ML) models.  This class was broken into three milestones to present progress.

# Team: 
Will Buchanan, Louis Quicksell, Ricky Powell

# Design Objectives: 
Provide a proof of concept residential energy disaggregation feedback mechanism to provide a breakdown of appliance-specific consumption information in realtime, in a nonintrusive manner (e.g. no extra wiring/electrical work) at a low cost. Such a device would involve current and voltage sensors, which would then break down the unique signature of an appliance.

# Problem Statement: 
#TODO

#Project Requirements
What requirements does the project have? For example, what accuracy do you need to create a compelling experience? How fast does it need to run? Are there any privacy concerns? Etc...: In the intended use case, the device would identify appliances that were plugged-in in real time. Thus the model would have to identify the appliance nearly instantaneously. The detail of the classification (not simply the type of appliance, but make, model, etc) would also be a prority for a compelling experience, however this is less of a priority within the scope of our proof of concept.