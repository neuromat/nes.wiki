The electrode layout setting involve the information related to the electrode configuration used in the acquisition of EEG raw data. This settings consists in the following:
* [[Electrode net setting | EEG Electrode Layout Settings#electrode-net-setting]]: the type or model of electrode used (ex. headbands and electrode caps, saline-based electrodes, needle electrode etc)
* [[Electrode position setting | EEG Electrode Layout Settings#electrode-position-setting]]: the electrode position or localization and 
* [[Electrode model setting | EEG Electrode Layout Settings#electrode-model-setting]]: the type or model of the electrode used.

### Electrode net setting
This tab allows to register information about the electrode system used in the acquisition of EEG raw data. 
- [[Manufacturer | Manufacturer]]: the manufacturer of the electrode system used in the current experiment.
- [[Equipment identification | EEG Electrode Net / Cap]]: the name of the electrode net used in this experiment.
- [[Electrode localization system | EEG Electrode Localization System]]: the system of the physical placement and designations of electrodes on the scalp. This system can be standardized (ex. International Federation in Electroencephalography and Clinical Neurophysiology) such as 10-20 system, 10-10 system, 10-5 system or can be a proprietary design of a specific manufacturer.

Note: If the wanted manufacturer, identification and/or the electrode localization system do not exist, they should be added in the [[equipment set up | equipment set up ]] module.

![Screenshot of the screen for EEG Electrode Layout Setting]
(https://github.com/neuromat/nes/blob/dev/resources/EEG%20electrodeLayoutSettings_v0.10.png)

### Electrode position setting

In this tab is possible to see the image map of the electrode system selected. In the right side of the page is shown, the electrode positions used in the experiment. The positions are labeled with the reference name of the system selected.  
In the editing mode is possible to change the electrode position used by clicking in the check box to enable or disable the position selected. The image map will change showing the choices done. 

Note: If the wanted image map does not exist, this should be added in the [[equipment set up | equipment set up ]] module in the item Electrode Localization System. 

![Screenshot of the screen for EEG Electrode Layout Setting]
(https://github.com/neuromat/nes/blob/dev/resources/EEG%20electrode%20position%20v0.10.png)

### Electrode model setting

This tab shows a list with the electrode positions and the model of electrode used in each position. In the editing mode is possible change the model of a specific electrode.

Note: If the wanted electrode model does not exist, this should be added in the [[equipment set up | equipment set up ]] module in the item [[Electrode Model | Electrode Model]].

![Screenshot of the screen for EEG Electrode Layout Setting]
(https://github.com/neuromat/nes/blob/dev/resources/electrode%20model%20setting%20v0.10.png)


[[Back to EEG Settings | EEG Settings]]