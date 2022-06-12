Once you're lucky enough to get the desired .csd file without any visible error, you have several options to start working with it (assuming that you already have [Csound](https://csound.com/) installed):

1. Run it as it is. 
You have some patch in Nord, the oscillator is connected to filters, some logic controls the routing, and your patch can work (at least some time) without any control from your side, and you just wanna hear the result. In this case everything is already done for you. Just put your name.csd file in the home directory, open terminal and run
`csound -odac name.csd `
The csd will run for a very long time. Once you decide to stop it, press Ctrl+C on Windows and Linux, Cmd + c on Mac to kill the running process in terminal.

2. Render the sound.
By default, the CsScore part of csd orders Csound to run for a very long time. You need to fix it manually. Look for the three lines right after the <CsScore> tag, e.g.
`i1 0 [60 * 60 * 24 * 7]
i2 0 [60 * 60 * 24 * 7]
i3 0 [60 * 60 * 24 * 7]`
You have to write the following instead
`i1 0 30
i2 0 30
i3 0 30`
In this case you'll get 30 secs of sound.
To render the sound you have to open terminal and write
`csound -otest.wav name.csd`


3. Use the Csound score

4. Use RT MIDI

5. Use MIDI file

