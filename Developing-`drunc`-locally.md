# What does it mean to develop locally?

It's important to realise that without access to DUNE-DAQ releases, you will **not** be able to operate the DUNE DAQ. Testing is a key part of the development effort, 

If you want to work on a machine that is not managed by a HEP department, or at a lab, you will need to have 
 - Access to [CVMFS](https://cvmfs.readthedocs.io/en/stable/) - this is CERN's software distribution service. You will also need access to the `dunedaq-development.opensciencegrid.org` area.
 - Installations of 
    - [`docker`](https://docs.docker.com/engine/install/#server).
    - [`pocket`](https://github.com/DUNE-DAQ/pocket).

Useful links:
 - [How to run the DUNE DAQ with containerized kafka](https://github.com/DUNE-DAQ/drunc/wiki/Running-drunc-with-pocket-kafka).
 - [Running `drunc`](https://github.com/DUNE-DAQ/drunc/wiki/Running-drunc).
