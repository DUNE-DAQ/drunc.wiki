If you have modified `drunc`, you need to check that you have not broken the following things, and that they are still working _before_ merging:
 - drunc's README
 - [Configurations in appmodel/test/config](https://github.com/DUNE-DAQ/appmodel/blob/develop/test/config)
 - [All the listrev configurations](https://github.com/DUNE-DAQ/listrev/tree/develop/config)
 - [scripts in daqconf](https://github.com/DUNE-DAQ/daqconf/tree/develop/scripts)
 - [NP02 configurations](https://gitlab.cern.ch/dune-daq/online/ehn1-daqconfigs)
 - [All of the automated regression tests](https://github.com/DUNE-DAQ/dfmodules/tree/develop/integtest)
 - [The software area instructions](https://github.com/DUNE-DAQ/daqconf/wiki/Instructions-for-setting-up-a-software-area-for-fddaq%E2%80%90v5.2.0-development)
 - Whatever interactive samples we provide for users and developers (?)

Create PRs and reference the original `drunc` PR in it.