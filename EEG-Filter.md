The fact that the potential differences fluctuate as a function of time implies that the recorded EEG signals have a certain bandwith. For the majority of EEG investigations the recorded signal lies between 1 Hz and 70 Hz. Information will be lost if the frequency response of the recording channel is narrower than the frequency range of the EEG signal. If the frequency range of the recording channel is wider than the bandwith of the EEG signal, noise in the recorded data will contain additional irrelevant information. EEG recording channels are equipped with adjustable high pass and low pass filters by which the frequency response can be restricted to the frequency band of interest.
This setting allows to register the information about the filter used in the experiment. The information that can be registered are the following:

* Filter type: Once data are stored, digital filtering can be used. The strength of the analog filters is limited thus for displaying and processing of the signals further decreasing of DC (direct current) components is usually needed. It is possible to choose from linear (FIR, IIR) filtering or novel non-linear filtering methods. The choice should be done according to the objectives put on the signal processing.
* High pass cutoff(Hz): is a filter that passes signals with a frequency higher than a certain cutoff frequency and attenuates signals with frequencies lower than the cutoff frequency.
* Low pass cutoff(Hz):is a filter that passes signals with a frequency lower than a certain cutoff frequency and attenuates signals with frequencies higher than the cutoff frequency.
* Order: is the maximum delay, in samples, used in creating each output sample. In specific way the filter order is the (effective) impulse response duration. Its unit of measurement is integer

Note: If the filter type does not exist, this must to be added in the [[equipment | equipment]] module.

![Screenshot of the screen for EEG Filter Settings]
(https://github.com/neuromat/nes/blob/dev/resources/EEG%20Filter%20v0.10.png)

[[Back to EEG Settings | EEG Settings]]