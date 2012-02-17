Pulse Generation
================
Pulses specified using the `PatternGen` class. The pulse and channel parameters are stored in two parameter files.

Initial setup
-------------
Use the MATLAB commands `setpref('qlab', 'pulseParamsBundleFile', path)` and `setpref('qlab', 'Qubit2ChannelMap', path)` to set the path where these files are stored (eg. `experiments/muWaveDetection/cfg/pulseParams.json` and `experiments/muWaveDetection/cfg/Qubit2Channel.json`). To create the initial versions of these parameter files, copy the 'example' files in the `cfg` directory (e.g. copy `pulseParams.example.json` to `pulseParams.json`). These files contain pulse parameters keyed to qubit names and channel names. The JSON format is human-readable, but you can also use `PulseParamGUI` to create/edit the `pulseParam.json` file.

### Parameters keyed to qubit name

* piAmp - in DAC levels
* pi2Amp - in DAC levels
* sigma - width of Gaussians, tanh, etc in samples
* delta - derivative scaling factor for DRAG pulses, dimensionless
* pulseLength - total pulse length (eg, 4*sigma) in samples
* pulseType - (eg. 'square', 'gauss', 'drag')
* buffer - space to put between points, in samples
* modFrequency - the detuning of the qubit from the pulsing frame (e.g. if the carrier frequency is 4.1 GHz and the qubit frequency is 4.0 GHz, then this is -100e6)

### Parameters keyed to channel name

* delay - shifts entire waveform forward or back by this # of samples. Negative delays shift earlier in time (shift 'left').
* offset - channel offset in DAC levels. For the TekAWGs, set this to 8192. For the BBNAPS, set it to 0.
* bufferPadding - pad pulse buffers by this number of points on each side
* bufferReset - minimum time between buffer pulses
* bufferDelay - shifts buffer channel by this # of samples. Same sign convention as *delay*.
* correctionT - amplitude imbalance and phase error correction matrix
* samplingRate - the output sample rate of the channel in samples/second.
* linkList - set to true to enable link list generation (i.e. if using this channel with a BBN APS)