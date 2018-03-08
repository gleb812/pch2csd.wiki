To properly map parameters of the modules in a Nord Modular patch to Csound code, the converter requires a few annotations to be added to the user defined opcodes (UDOs) implementing those modules. The annotations describe:

- How to map a module parameter value from MIDI representation as it’s stored in the patch file to the actual value that is meaningful in the context of a module (pitch, milliseconds, amplitude in different scales, etc.).
- Order and type (control- or audio-rate) of the inlets and outlets in a module.
- Human readable parameter names for easier module implementation.
- TODO information.

This pages describes how to use these annotations.

TODO