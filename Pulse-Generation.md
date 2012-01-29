Pulse Generation Documentation
==============================

Pulses specified using the `PatternGen` class. The pulse and channel parameters are stored in a parameter bundle file.

Initial setup
-------------
Use the MATLAB `setpref('pulseParamsBundleFile', path)` command to set the path where this file is stored (eg. `experiments/muWaveDetection/cfg/pulseParamBundles.mat`). To create the initial version of this parameter file, copy `pulseParams.example.mat` to `pulseParams.mat`. This file contains MATLAB dictionaries, with parameters keyed to qubit names or channel names.

### Parameters keyed to qubit name

* piAmp - in DAC levels
* pi2Amp - in DAC levels
* sigma - width of Gaussians, tanh, etc in samples
* delta - derivative scaling factor for DRAG pulses, dimensionless
* pulseLength - total pulse length (eg, 4*sigma) in samples
* pulseType - (eg. 'square', 'gauss', 'drag')
* buffer - space to put between points, in samples

### Parameters keyed to channel name

* delay - shifts entire waveform forward or back by this # of samples. Negative delays shift earlier in time (shift 'left').
* offset - channel offset in DAC levels. For the TekAWGs, set this to 8192. For the BBNAPS, set it to 0.
* bufferPadding - pad pulse buffers by this number of points on each side
* bufferReset - minimum time between buffer pulses
* bufferDelay - delay of buffer channel in # of samples. This value should always be positive and represents a shift to the left (this is inconsistent with the 'delay' parameter and is liable to be changed)
* correctionT - amplitude imbalance and phase error correction matrix
* passThru - set to true if using this channel with a BBN APS