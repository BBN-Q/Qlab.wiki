Pulse Generation
================
Pulses specified using the `PatternGen` class. The pulse and channel parameters are stored in two json encoded parameter files: the *pulseParams.json* file which gives calibration and timing information and the *Qubit2ChannelMap.json* which maps the logical qubit channels to physical AWG channels.  Currently the BBN-APS and Tektronix 5000 AWGs are supported out of the box. These files contain pulse parameters keyed to qubit names and channel names. The JSON format is human-readable, but you can also use `PulseParamGUI` to create/edit the `pulseParam.json` file.

Initial setup
-------------
Use the MATLAB commands `setpref('qlab', 'pulseParamsBundleFile', path)` and `setpref('qlab', 'Qubit2ChannelMap', path)` to set the path where these files are stored (eg. `experiments/muWaveDetection/cfg/pulseParams.json` and `experiments/muWaveDetection/cfg/Qubit2Channel.json`). To create the initial versions of these parameter files, copy the 'example' files in the `cfg` directory (e.g. copy `pulseParams.example.json` to `pulseParams.json`). 

### Parameters keyed to qubit name

* piAmp - in DAC levels
* pi2Amp - in DAC levels
* sigma - width of Gaussians, tanh, etc in samples
* delta - derivative scaling factor for DRAG pulses, dimensionless
* pulseLength - total pulse length (eg, 4*sigma) in samples
* pulseType - (eg. 'square', 'gauss', 'drag')
* buffer - space to put between points, in samples
* modFrequency - the detuning of the qubit from the pulsing frame in MHz (e.g. if the carrier frequency is 4.1 GHz and the qubit frequency is 4.0 GHz, then this is -100)

### Parameters keyed to channel name

* delay - shifts entire waveform forward or back by this # of samples. Negative delays shift earlier in time (shift 'left').
* offset - channel offset in DAC levels. For the TekAWGs, set this to 8192. For the BBNAPS, set it to 0.
* bufferPadding - pad pulse buffers by this number of points on each side
* bufferReset - minimum time between buffer pulses
* bufferDelay - shifts buffer channel by this # of samples. Same sign convention as *delay*.
* correctionT - amplitude imbalance and phase error correction matrix
* samplingRate - the output sample rate of the channel in GS/s.
* linkList - set to true to enable link list generation (i.e. if using this channel with a BBN APS)

Pulse Labels
------------

PatternGen understands the following pulse labels. Use of one of these labels essentially chooses certain parameters from the defaults passed in to the PatternGen constructor.
* Pulses with fixed amplitudes - Xp, Xm, X90p, X90m, X45p, X45m, Yp, ..., Up, ..., U90m
* Pulses with variable amplitude - Xtheta, Ytheta, Utheta
* Flux pulses - (variable amp) Zf, (fixed amp) Zp, Zm, Z90p, Z90m
* Measurement pulses - M

The first letter of the pulse label indicates the rotation axis (the 'angle' parameter) of the pulse. So, X90p is a rotation about X, Y90p is a rotation about Y, and U90p means that you will specify the angle.

Example use
-----------

Here is an example Hahn echo experiment producing output for the BBN APS:

    basename = 'Echo';
    fixedPt = 20000;
    cycleLength = 24000;

    % load config parameters from file
    params = jsonlab.loadjson(getpref('qlab', 'pulseParamsBundleFile'));
    qubit = 'q1';
    qParams = params.(qubit);
    qubitMap = jsonlab.loadjson(getpref('qlab','Qubit2ChannelMap'));
    IQkey = qubitMap.(qubit).IQkey;

    pg = PatternGen('dPiAmp', qParams.piAmp,
        'dPiOn2Amp', qParams.pi2Amp,...
        'dSigma', qParams.sigma,...
        'dPulseType', qParams.pulseType,...
        'dDelta', qParams.delta,...
        'correctionT', params.(IQkey).T,...
        'dBuffer', qParams.buffer,...
        'dPulseLength', qParams.pulseLength,...
        'cycleLength', cycleLength,...
        'linkList', params.(IQkey).linkListMode);

    numsteps = 100;
    stepsize = 60;
    delaypts = 0:stepsize:(numsteps-1)*stepsize;
    anglepts = 0:pi/8:(numsteps-1)*pi/8;
    patseq = {{...
        pg.pulse('X90p'), ...
        pg.pulse('QId', 'width', delaypts), ...
        pg.pulse('Yp'), ...
        pg.pulse('QId', 'width', delaypts), ...
        pg.pulse('U90p', 'angle', anglepts), ...
        }};

    ChParams = params.BBNAPS12;
    nbrRepeats = 1;
    nbrPatterns = length(patseq)*nbrRepeats;
    segments = nbrPatterns*numsteps;
    fprintf('Number of sequences: %i\n', segments);

    for n = 1:nbrPatterns;
        IQ_seq{n} = pg.build(patseq{floor((n-1)/nbrRepeats)+1}, numsteps, ChParams.delay, fixedPt);
    
        % to put a trigger in each sequence, uncomment the following line
        %IQ_seq{n} = pg.addTrigger(IQ_seq{n}, fixedPt - 100, 100);
    end

    % concatenate link lists
    ch12seq = IQ_seq{1};
    for n = 2:(nbrPatterns)
        for m = 1:length(IQ_seq{n}.linkLists)
            ch12seq.linkLists{end+1} = IQ_seq{n}.linkLists{m};
        end
    end

    % export with the same sequence on channels 1&2 and 3&4
    exportAPSConfig(myexportdir, basename, ch12seq, ch12seq);