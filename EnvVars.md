# Environment variables
There are several environment variables that we use in the run control that have an accepted practice. Here are the rough guidelines on how they should be used

## `DUNEDAQ_DB_PATH`
This is a list of all the paths that are used when searching for a configuration file. When searching, OKS searches all the paths and its direct parents for matches to configuration files. This is documented [here](https://github.com/DUNE-DAQ/drunc/pull/822). When setting up a work area, the DB path points to all the repositories that are on CVMFS. When a repository is cloned locally, the local path is prepended to the `DUNEDAQ_DB_PATH` env var, therefore when matching against entries in `DUNEDAQ_DB_PATH`, a developer will typically take the first match instance. This is intended to replicate the behaviour of `LD_LIBRARY_PATH`.
