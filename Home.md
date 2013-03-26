Welcome to the Qlab wiki!

Usage Topics
=====

* [[Pulse Sequence Generation]]
* [[Arbitrary Pulse Sequencer]]
* [[Software Setup]]
* [[Data File Format]]

Release Notes
=============

Version 1.0
-----------
This version represents a large departure from the previous API.
* New, more easily scriptable ExpManager class
* GUIs to create settings files now in PyQLab repo
* Asynchronous data acquisition and plotting/looping, for nearly continuous streaming of single-shot data
* Easily extend to an arbitrary number of measurement channels, including correlation channels.
* **Driver**: Holzworth HS9000

Version 0.10
-----------
* RB tomography sequences and analysis
* FFTScope utility
* APS streaming fixes
* Fixes APS hot-plug crash bug

Version 0.9
-----------
New features:
* Berkeley Nucleonics driver
* PhaseMatrix driver
* compact PatternGen itializers (e.g. `pg = PatternGen("q1")` where "q1" is a valid qubit label)
* Re-organized pattern generation to use new Pulse class. Adds pretty-printing of pulse sequences with `pg.print()`
* Fancy Python-based sequence plotter
* Expanded APS memory to 32k waveform points and 8k LL entries
* Robust tomography sequences and analysis

Fixes:
* Found and fixed various edge cases in APS data streaming
* Trigger pulses now work on the APS, even for trigger delays greater than the length of the current entry

Version 0.8
-------------
* Completely re-written APS firmware. New features include: 2x waveform memory, 4x link list memory, faster data transfers, internal trigger intervals, smaller minimum LL entry size (8 samples), and pulsing idle LED.
* Microwave source driver updates to work with GPIB or ethernet connections
* Alazar card now works with muWaveSweep and TimeDomain
* AWG settings now updated whenever TimeDomain.json is updated

Version 0.7.1
-------------
* **bug fix** - APS driver now correctly handles sequence files with only a single bank of data per channel

Version 0.7
-----------
* Multi-channel pulse compiler
* Completely re-written libaps driver. Data transfers are roughly 10x faster (down to 11ms per channel of link list data). Supports a basic streaming mode to continuously send banks of link list data to the device. Pushed much more of the model into the C/C++ layer, so that MATLAB and python drivers are now just thin wrappers around the same base code.
* Automated APE and SPAM calibration
* All cfg data is now in JSON format.

Version 0.6
-----------
* Now uses an HDF5 data storage format. Data loading is now self-contained -- we no longer need to generate experiment loop structures just to plot and manipulate data
* APS sequence data is now also stored in an HDF5 format. Gone are the days of looking for waveforms or link lists at "#ref/g"...
* Improved USB interface to APS.
* KT frequency estimation used to seed Ramsey/Rabi fits

Version 0.5
-----------
* Fixes simultaneous write commands to all 4 channels in an APS unit -> run() commands now work with all 4 channels enabled
* Fixes glitches in APS channel output
* New - specify marker/trigger outputs on APS link lists
* New - fast error checking of waveform and link list data on APSes
* Writing link list data to APS is now 3x faster
* New - full arbitrary-axis pulse generation in PatternGen. Currently implemented for Tektronix target, only.
* New - single-shot measurement fidelity sweeper
* New - digital low-pass filtering in digital homodyne (5th order Bessel filter)
* New - Pauli twirl and interleaved RB overlap tomography routines
* Improvements to Python APS GUI
* Qlab experiment GUIs now use a flexible layout manager, so that controls will re-size with the GUI window
* Fast plot updates, and plotting no longer steals focus from the active window
* New - QPC initialization routine
* New - Anritsu spectrum analyzer driver

Version 0.4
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