The Analogue-to-Digital conversion (ADC) performs the conversion of the waveform into a series of numerical values. NES allows to configure the ADC instrument used in the EEG or EMG experiment.

* [[View the list of A/D Converter | A/D Converter#view-the-list-of-a/d-converter ]]
* [[Add A/D Converter | A/D Converter#add-A/D-Converter ]]

#### View the list of A/D Converter
This page shows the list of amplifiers registered in NES. By clicking a item of the list you can edit this item.

![Screenshot from the screen ADC list]
(https://github.com/neuromat/nes/blob/master/resources/adconverter_list_v1.0.png)

#### Add A/D Converter
The values can be stored in the computer memory, manipulated and then redisplayed as waveforms on a computer screen. The information that should be register when add a new A/D converter are show in the next screen:

![Screenshot from the screen ADC add] 
(https://github.com/neuromat/nes/blob/master/resources/adconverter_add_v1.0.png)

* [[Manufacturer | Manufacturer]]: the name of the A/D Converter manufacturer. This information is mandatory.
* Identification: the name of the model of the A/D Converter. This information is mandatory.
* Description: some information about the A/D Converter.
* Serial number: the serial number of the equipment.
* Signal-to-noise ratio (SNR): is a measure used in science and engineering that compares the level of a desired signal to the level of background noise. It is defined as the ratio of signal power to the noise power, often expressed in decibels. A ratio higher than 1:1 (greater than 0 dB) indicates more signal than noise. 
* Sampling rate: sampling is the reduction of a continuous signal to a discrete signal. The rate at which the waveform data is sampled in order to convert it into a numerical format is known as the sampling rate. The sampling rate is usually expressed in Hz, for example 240 Hz is 240 times per second. The minimum acceptable sampling rate is 2.5 times greater than the highest frequency of interest but most digital EEG systems will sample at 240 Hz.
* Resolution: The resolution of the converter indicates the number of discrete values it can produce over the range of analog values. The resolution determines the magnitude of the quantization error and therefore determines the maximum possible average signal to noise ratio for an ideal ADC without the use of oversampling. The values are usually stored electronically in binary form, so the resolution is usually expressed in bits.

[[Back to Equipment | Equipment]]