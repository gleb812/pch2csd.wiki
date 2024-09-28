### 1. Inputs
The original NM2 possessed 4 inputs (1/2 and 3/4). In the simulation mode, not every device will have some inputs. Probably some configuration approach should be proposed. Maybe some default settings for the wrapper. Also, the user should be warned if the current patch uses audio input.

### 2. Buses 
The original NM2 had 4 bus channels to route the audio between so-called Slots, or layers. This leads us the next question.

### 3. Slot
There are 4 Slots in the original NM2 (Slots A...D). Each posses VA part and FX part. The VA part can be polyphonic. In the current implementation we have a single SLOT A. Most patches are just one-slot patches, though to provide the compatibility, probably we have to support NM2 performance format. 

  