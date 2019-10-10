Pandora is a software framework that's used for pattern recognition in high energy physics experiments.

## I know nothing about Pandora, where do I begin?
- If you are interesting in developing Pandora, probably the best starting place is to work through the slides for 2016 Pandora workshop that was held in Cambridge. You can find all of the resources [here](https://github.com/PandoraPFA/Documentation/tree/master/Pandora_LAr_Workshop).
- Please see the wiki page [Pandora: Debugging the workshop](https://github.com/a-d-smith/cam-neutrino-onboarding/wiki/Pandora:-Debugging-the-workshop) as there may be some quirks with the first part of the workshop (e.g. you have a new version of software X on your laptop, and the workshop was written for an older version.. what do I do?). 
  - Talks 1-3 compliment the [Pandora SDK paper](https://arxiv.org/abs/1506.05348), which is also useful to read.
  - Talks 4-7 compliment the [Pandora MicroBooNE paper](https://arxiv.org/abs/1708.03135), which is again very much worth reading. Please keep in mind that as the software develops, some of the algorithms described here will become out of date. But it's a good starting point!
  - Talk 8 and Exercises 1 & 6 are about interfacing with LArSoft. (If you know what LArSoft is already, then read them, if not then probably just come back to them when LArSoft comes into your life naturally)
  - The other exercises are very much worth working through! If you run into any problems or have questions, ask someone or consult this wiki (maybe someone has had the same problem before)

## The github repositories
All the code for Pandora lives here: [https://github.com/PandoraPFA](https://github.com/PandoraPFA?tab=repositories). The code is separated out into many different repositories, but if you work on an LArTPC experiment arguable the most important are:
- [Documentation](https://github.com/PandoraPFA/Documentation). Contains links to relevant papers, instructions on how to install Pandora, and the 2016 Pandora workshop.
- [PandoraPFA](https://github.com/PandoraPFA/PandoraPFA). Metadata package to bring together and build multiple Pandora libraries. Helps to install Pandora, follow the build instructions in the documentation for more information.
- [PandoraSDK](https://github.com/PandoraPFA/PandoraSDK). Pandora's software development kit (SDK), contains the core application programming interfaces (APIs) that allow applications to communicate with algorithms and vice-versa.
- [LArContent](https://github.com/PandoraPFA/LArContent). Contains all of the algorithms that we use for liquid argon experiments.
- [LArReco](https://github.com/PandoraPFA/LArReco). A lightweight standalone application for testing and developing Pandora. You'll need input files in `xml` or `pndr` (linux only) format to use this application (we have many available on the Cambridge machines!). This application is great for developing new algorithms and testing out ideas.
- [LArPandora](https://github.com/PandoraPFA/LArPandora). The application that drives Pandora within the LArSoft framework. You'll need input files in `ART root` format, and run Pandora embedded in LArSoft. This application is what's used by the experiments in their productions.
- [LArMachineLearningData](https://github.com/PandoraPFA/LArMachineLearningData). Contains the weights (etc.) for pre-trained classifiers, and the scripts required to train your own. You'll need this if you want to run any of the machine learning based algorithms (e.g. SVMs, BDTs).
