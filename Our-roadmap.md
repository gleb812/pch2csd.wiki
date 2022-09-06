The [pch2csd](https://github.com/gleb812/pch2csd) project roadmap consists of the following steps:

## 1. To provide a working Csound model for any Nord G2 module, included in the latest version of Nord 
By the working Csound model we assume, that it passes minimal working requirements, i.e. it's ins/out/maps/parameters are formally OK, Csound code has no errors, and. of course, the output at least slightly corresponds to the original Nord module.  

### 1.1 To provide a working Csound model for any Nord G2 module
It is widely known that there are number of so-called 'hidden' modules in Nord. See [Brunov post at electro-forum.com](https://electro-music.com/forum/viewtopic.php?t=54650) Some of them seem rather interesting. 

## 2. To provide an adequate Csound model for any Nord G2 module
Every model should behave as close as possible to the original Nord's one. For sure, some modules will be pretty tough to reverse their behavior and copy it. See  [PCH2CSD_STATUS.doc](https://github.com/gleb812/pch2csd/blob/master/docs/PCH2CSD%20STATUS.docx)  file for some more details.

## 3. To organize the testing session for factory presets (Nord G2 4 factory banks)
We suppose that even if all modules will be carefully reversed and translated to Csound, their combinations i.e. Nord patches, would provide some different behavior, especially for random-based patches. Thus, we will publish the results of initial testing session outcome analysis. 

## 4. To start integration with some GUI project
We are looking forward for collaboration with some alternative Nord G2 editor project. The integration of our sound core and someone else's GUI should result into a real software-only clone of Nord G2, which should create a lot of benefit.

## 5. To add some other Nord G2 editor features
This step may include implementation of controller panels, variation selection support, mutator etc.
It is hard to predict the outcome here. 

Feel free to share your ideas and [become a part](https://github.com/gleb812/pch2csd/wiki/Beta-tester-guide) of the project!
  