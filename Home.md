Welcome to `drunc` wiki!

# Active developers
## Current topics
* Controller - James Pawel Aurash
* PM (broadly) - Aurash Miruna Emir
* K8s - Claudia Michal
* Session Manager - Aurash Miruna Pawel
* Utilities, other repositories - Emir Pawel Claudia
* Architecture, Deisgn (pulling branches, testing, discussions) - Aurash, Pawel, James, Marco, Emir
* Resource Manager - Marco, Pawel, James, Michal
* gRPC(rich error handling) - Miruna, Aurash
* Testing and maintenance - Emir, James, Pawel
* Documentation - Pawel
* Run Control - Emir, Pawel, James
* CI - Emir, Pawel, Aurash

## Future topics
* Authorization service - Miruna, Aurash
* Authentication - Miruna, Aurash
* Run Control service definition - TBC
* Migration to service architecture - TBC

# Users with access to clusters for running `daqsystemtest_integtest_bundle.sh`
## EHN1
Marco Pawel Michal James Claudia Emir

## daq.fnal.gov
Marco Pawel Michal

# Setting up
If you are trying to run `drunc` you now need to have a DUNE-DAQ environment, with `cvmfs` available, see setup instructions [here](https://github.com/DUNE-DAQ/drunc/wiki/Setup-drunc-with-DUNE-DAQ).

# [Running drunc](https://dune-daq.github.io/drunc/Running-drunc/)
Once you have drunc, you can look at the [quick start instructions](https://dune-daq.github.io/drunc/Running-drunc/).

The connectivity service currently has statically defined ports, hence you need to check if there are any other `drunc` users on the physical host you are running on. If there are, when you `boot` you will likely get an error of 
```
drunc.utils.grpc_utils.ServerUnreachable: ('failed to connect to all addresses; last error: UNKNOWN: ipv4:127.0.0.1:3333: connection attempt timed out before receiving SETTINGS frame', 14)
```
To resolve this issue, the current recommendation is to use a different physical host on which there are no other `drunc` users.


If you need more details:
 - [Process manager](https://github.com/DUNE-DAQ/drunc/wiki/Process-manager)
 - [Controller](https://github.com/DUNE-DAQ/drunc/wiki/Controller)
 - [Unified shell](https://github.com/DUNE-DAQ/drunc/wiki/Unified-shell) (merges the controller and process manager shells)
 - [FSM](https://github.com/DUNE-DAQ/drunc/wiki/FSM)

# Testing `drunc`
 - [Instructions for the latest nightly on the v5 variant](https://github.com/DUNE-DAQ/drunc/wiki/Testing-drunc-with-the-latest-nightly)
 - [Instructions for v5.0.0 (OKS)](https://github.com/DUNE-DAQ/drunc/wiki/Testing-drunc-with-v5.0.0)
 - [Instructions for v4.2.0](https://github.com/DUNE-DAQ/drunc/wiki/Testing-for-v4.2.0)

# Developing
If you are a drunc developer, read [these instructions](https://github.com/DUNE-DAQ/drunc/wiki/Developping-guidelines) and the [before merging instructions](https://github.com/DUNE-DAQ/drunc/wiki/Before-merging).

If are developing a user interface for `drunc`.

 - [Messaging cormat](https://github.com/DUNE-DAQ/drunc/wiki/Messaging-format) (valid for all the drunc endpoints)
 - [Process manager endpoint description](https://github.com/DUNE-DAQ/drunc/wiki/Process-Manager-interface)
 - [Controller endpoint description](https://github.com/DUNE-DAQ/drunc/wiki/Controller-interface)
 - [I need another command for my application](https://github.com/DUNE-DAQ/drunc/wiki/I-need-another-command-for-my-application)


If you would like to know what comes next, see the [roadmap](https://github.com/DUNE-DAQ/drunc/wiki/Roadmap) and [issues](https://github.com/DUNE-DAQ/drunc/issues). If you encounter any bugs/missing features with `drunc`, please raise them as [issues](https://github.com/DUNE-DAQ/drunc/issues) but do check existing issues before posting.

For a list of strand of work that need to happen before `drunc` can use them, see this [this list](https://github.com/DUNE-DAQ/drunc/wiki/Dependent-development).

# Release notes
... are [here](https://github.com/DUNE-DAQ/drunc/wiki/Release-notes)

