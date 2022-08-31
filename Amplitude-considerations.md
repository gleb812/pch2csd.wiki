When using Csound, or any other computer music language, we typically understand the signal level of **-1...+1** as the level with maximum amplitude. A little more gain, and you'll get a truncating. Meanwhile, Nord Modular G2 has the _Patch Level_ controller (**-78...0** dB) and output pad (**0**/**+6** dB). Moreover, the maximum level signal (i.e. _Constant_ module at the value of 64, or any _Osc_ sine output) will be around **-12** dBfs. 

We should also mention here that the _Out_ module includes brickwall limiter, which allows maximum gain of **+12** dB (or 4 times of maximum level). All these values were measured using Demo version of Nord Modular G2 to exclude any DAC/ADC factors in case of the real device.

Thus, the maximum overall level of the patch (Patch Level = 0dB, Pad = +6 dB, OscA output is multiplied by 4) is 0 dB, which is quite nice. It means that in terms of Csound, the (maximum) output level of _OscA_ (or any other unit) is -18 dB, or 0.125.  

However, this is not really useful, since we use to have every signal within the (-1..+1) or (0..1) ranges. The solution is to keep the following ranges BEFORE _Out _unit:
* Audio range (bipolar): -01...+1
* Control range (unipolar): 0...+1
* Control range (bipolar): -1...+1
* Logic (low/high): 0 / +1

As we remember, the maximum amplitude gain before _Out _limiting is 4. So the built-in limiter should be -4...+4. Meanwhile, such signal should be at -6 dB when _Patch Level_ is 0 dB, and Pad is 0 dB. It means, we should downscale it by 8, i.e maximum level of 4 becomes 0.5. After that, pushing _Pad _button to get additional +6 dB gain will rise the signal to 0 dB.     

   

