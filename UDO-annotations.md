To properly map parameters of the modules in a Nord Modular patch to Csound code, the converter requires a few annotations to be added to the user defined opcodes (UDOs) implementing those modules. The annotations describe:

- How to map a module parameter from MIDI (as it’s stored in the patch file) to the actual value that is meaningful in the context of a module (pitch, milliseconds, amplitude in different scales, etc.).
- Order and type (control- or audio-rate) of the inlets and outlets in a module.
- Human readable parameter names for easier module implementation.
- TODO information.

This page documents what type of annotations the converter supports, as well as how to use them.

## Understanding annotations

Annotations are non-block Csound comments that conform to a special format. In general, an annotation looks like this:

```
;@ annotationType argument1, argument2, ...
```

It starts with a semicolon immediately followed by the ‘at’ symbol (`;@`). Csound will treat such line as comment, but the ‘pch2csd’ tool recognizes it as special and will try to process it. The next token identifies the type of information this line contains followed by comma-separated arguments, which represent the ‘data’ used by the converter to generate code.

## Practical guide