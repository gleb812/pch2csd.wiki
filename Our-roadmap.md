The [pch2csd](https://github.com/gleb812/pch2csd) project roadmap consists of the following steps (updated 08/01/2026):

## 0. To develop a modern web interface for Nord Modular patch editing and conversion

### 0.1 Basic JSON patch editor
Create a web application that can load, view, and edit JSON exports of NM G2 patches. The interface should provide visual representation of modules and cables, with drag-and-drop module placement and real-time parameter editing. This will serve as a foundation for a modern patch editor while maintaining compatibility with the existing pch2csd ecosystem.

### 0.2 Integrated file conversion in browser
Port the core pch2csd parsing and conversion logic to JavaScript/TypeScript, enabling direct .pch2 file processing and Csound file generation entirely in the browser. This should make the tool accessible to all users through a web interface.

### 0.3 Audio synthesis and testing environment
Integrate Csound.js / Web Audio API to enable real-time patch audition within the browser. Users should be able to test their patches with MIDI input, visualize audio output, and make informed editing decisions based on actual sound results, creating a complete web-based workstation.

## 1. To provide a working Csound model for any Nord G2 module, included in the latest version of Nord 
By the working Csound model we assume, that it passes minimal working requirements, i.e. its ins/out/maps/parameters are formally OK, Csound code has no errors, and, of course, the output at least slightly corresponds to the original Nord module.  

### 1.1 To provide a working Csound model for any Nord G2 module
It is widely known that there are number of so-called 'hidden' modules in Nord. See [Brunov post at electro-forum.com](https://electro-music.com/forum/viewtopic.php?t=54650) Some of them seem rather interesting. 

## 2. To provide an adequate Csound model for any Nord G2 module
Every model should behave as close as possible to the original Nord's one. For sure, some modules will be pretty tough to reverse their behavior and copy it. See  [PCH2CSD_STATUS.doc](https://github.com/gleb812/pch2csd/blob/master/docs/PCH2CSD%20STATUS.docx)  file for some more details.

## 3. To organize the testing session for factory presets (Nord G2 4 factory banks)
We suppose that even if all modules will be carefully reversed and translated to Csound, their combinations i.e. Nord patches, would provide some different behavior, especially for random-based patches. Thus, we will publish the results of initial testing session outcome analysis. 

## 5. To add some other Nord G2 editor features
This step may include implementation of controller panels, variation selection support, mutator etc.
It is hard to predict the outcome here. 

Feel free to share your ideas and [become a part](https://github.com/gleb812/pch2csd/wiki/Beta-tester-guide) of the project!
  