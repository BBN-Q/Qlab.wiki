Welcome to the Qlab wiki!

Release Notes
=============

Next release
------------
* Dramatic speed improvements in PatternGen. pg.bufferPulse() and pg.pulseFunction() are now at least 10x faster.
* Qubit->channel mapping now stored in human-readable JSON files
* Firmware improvements to the BBN APS
* Semi-definite programming code for maximum likelihood estimation of process tomography data
* Experiment quick-picker for TimeDomain

Version 0.3.1
-------------
* Adds README information

Version 0.3
-----------
* New GUI for managing qubit and channel parameters. This data is also now stored in the human-readable JSON file format.
* Fixed convergence issues with mixer amplitude and phase calibration search.
* New APS link list preprocessor, to ensure that only used waveforms and varients are stored in waveform memory.

Usage Topics
=====

* [[Pulse Generation]]