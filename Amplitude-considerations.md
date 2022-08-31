When using Csound, or any other computer music language, we typically understand the signal level of **-1...+1** as the level with maximum amplitude. A little more gain, and you'll get a truncating. Meanwhile, Nord Modular G2 has the _Patch Level_ controller (**-78...0** dB) and output pad (**0**/**+6** dB). Moreover, the maximum level signal (i.e. _Constant_ module at the value of 64, or any _Osc_ sine output) will be around **-12** dBfs. 

We should also mention here that the _Out_ module includes brickwall limiter, which allows maximum gain of **+12** dB (or 4 times of maximum level). All these values were measured using Demo version of Nord Modular G2 to exclude any DAC/ADC factors in case of the real device.

Thus, the maximum overall level of the patch (Patch Level = 0dB, Pad = +6 dB, OscA output is multiplied by 4) is 0 dB, which is quite nice. It means that in terms of Csound, the (maximum) output level of _OscA_ (or any other unit) is -18 dB, or 0.125.

Therefore,
* Audio range (bipolar): -0.125...+0.125
* Control range (unipolar): 0...+0.125
* Control range (bipolar): -0.125...+0.125
* Logic (low/high): 0 / +0.125    

