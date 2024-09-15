## PKevo v0.1
**Status**: _Achieved_ :white_check_mark:  
Also known as "Just get the Grammatical evolution started and ignore all chemical aspects". Goal is to create a working basis for the features to come. Version 0.1 should allow to execute a GE simulation and evolve towards a desired PKS Domain string using a valid context-free grammar (in [BNF](https://en.wikipedia.org/wiki/Backus%E2%80%93Naur_form)). As fitness function a simple string distance ([Levenshtein distance](https://en.wikipedia.org/wiki/Levenshtein_distance)) algorithm is used in order to showcase the potential benefits of using GE for evolving polyketides.

## PKevo v0.2
**Status**: _Achieved_ :white_check_mark:  
Goal is for the tool to no longer generate and evaluate domain strings, but instead actual molecules using [MØD](https://github.com/jakobandersen/mod), which is essential for the final evaluation achieved in version 0.3. Also, by now the tool is able to store simulation results persistently as files.

## PKevo v0.3
**Status**: _Achieved_ :white_check_mark:  
The next step after that will be to use a proper fitness function that will evaluate how a polyketide binds to a specific receptor. For this an integration with [LigandScout](https://docs.inteligand.com/ligandscout/) will be implemented.

## PKevo v0.4 (aka v 1.0)
**Status**: _Achieved_ :white_check_mark:  
Bringing it all together and final touches. At this point the tool should be ready for futher usage by others.