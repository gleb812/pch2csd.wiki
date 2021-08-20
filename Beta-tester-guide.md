We would like to thank you for your participation in the PCH2CSD Project as a beta tester!

The main objects of the Project's beta testing are to check the units behavior, to find out the transformation issues of the original NM2 patches, to perform auditory comparison between model and original NM2, and to perform technical comparison using FFT approach etc. 

# Work flow
In case you are not familiar with the Project, we advice you to read about it on the Project's [page](https://github.com/gleb812/pch2csd) and get more details from [this](https://arxiv.org/abs/1707.01653) paper by G. Rogozinsky, M. Chesnokov and E. Cherny.
Briefly the pch2csd utility should automatically wrap the pch2 format into the csd files for Csound. Each (for current unit statuses see [this] (https://github.com/gleb812/pch2csd/wiki/Module-implementation-status) link) Nord unit has its model written in Csound language. The pch2csd parses pch2 file for module list, their parameters and connections, then picks up required Csound models from local repository and organizes them in the Csound csd file. This file can be run in RT mode with MIDI support, or rendered into wav file. 

# Preparation
Prior to start the beta testing activity you need to install recent version of [Csound](https://csound.com/download.html) language. Obviously, you should have pch2csd installed (see [Installation](https://github.com/gleb812/pch2csd)). To be able to compare the Csound based models with the NM2 you should have original Clavia Nord Modular G2 unit, or install the free [demo](https://www.nordkeyboards.com/downloads/legacy/nord-modular-g2).

## Csound preparation
You may use local Csound version for your laptop/smartphone, or you may also want to check the Csound [online](https://ide.csound.com/).
In most cases you would like to hear the result and compare with the original, so first check whether you have sound with Csound on your system. Generally, you do not need to have an expertise in Csound to beta test the pch2csd. If you are using installed laptop version of Csound please do the following to check the sound output:
1. Be sure that your speakers are switched on
2. Open your terminal and run csound command to be sure that your local Csound copy is running
3. Create 1.orc file

`sr = 44100`

`ksmps = 16`

`0dbfs = 1`

`nchnls = 2`

`instr 1`
`a1 rand 0.25`
`outs a1,a1`
`endin`

and 1.sco file

`i1 0 5`

Then, having them both in the directory run 
`csound -odac 1.orc 1.sco`

This should play 5 seconds of the -12dBfs white noise using default sound device `dac`. In case you have several sound devices please try to use `dac1`, `dac2` instead of just `dac` in the `-o` key. 

If you're still not managed to get RT sound, or want to get the rendered audio, please use
`csound -otest.wav 1.orc 1.sco`
where `test.wav` will be the output audio file. So even if you have no sound from Csound output, you still able to drag this output file to some player or DAW.

## Nord G2 patches preparation
For more details on programming NM2 please refer to [manual](https://www.nordkeyboards.com/sites/default/files/files/downloads/manuals/nord-modular-G2/Nord%20Modular%20G2%20English%20User%20Manual%20v1.4%20Edition%201.4x.pdf). The tons of interesting patches can be found on electro-music [forum](https://electro-music.com/forum/forum-44.html). We kindly ask you to start from some simple patches first. 

## The testing
First you need to be sure that the pch2csd utility is OK with the contents of your patch.
Run `pch2csd -p your_patch_file.pch2` to be sure that all modules are presented. Please report an issue if some module returns error code!
Then try to wrap your pch2 file into csd file simply typing
pch2csd your_patch_file.pch2
This will result into creating of your_patch_file.pch2.csd file.
In case you want to render it into a wav file without playing it in RT please find the following lines in the end of the csd:
i3 0 [60 * 24 * 7] etc and substitute them for i3 0 10, where 10 is 10 secs duration of your file. Thus in case you want to get 1 minute of your patch sound, use i3 0 60.
When rendering, check the line overall amps in the Csound output. In case you have zeroes there, it means something went wrong and there is just silence. 



