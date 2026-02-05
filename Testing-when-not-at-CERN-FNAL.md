# Intro
These instructions are primarily for users who do not run their tests at EHN1 or FNAL. This page contains basic troubleshooting steps for running these tests on a separate host.

The [software area setup instructions](https://github.com/DUNE-DAQ/daqconf/wiki/Setting-up-a-fddaq%E2%80%90v5.6.0-development-area) are the same as they would be in another installation location, please follow those rules accordingly. 

## Running on the Imperial HEP cluster
Running the usual test session **manually** with a sequence of FSM transitions runs as expected on the IC HEP cluster, including `lx04`, `lx05`, and `lx06`. Check the number of active users on any given host before running these tests, these interactive nodes are primarily for development and testing, but there are users who use this to run more intensive scripts which can interfere with the results.

The integration test bundle can be run as
```bash
daqsystemtest_integtest_bundle.sh --stop-on-failure
```

The other options for this script can be viewed using `daqsystemtest_integtest_bundle.sh --help`.

Note - if there is development that is changing the behaviour of the interface with operational monitoring or ERS metric publishing, it is recommended for the user to request the following tests to be by a user who has access to the EHN1 cluster
 - [minimal_system_quick_test.py](https://github.com/DUNE-DAQ/daqsystemtest/blob/e61e6b89c957fdfa957f93e6c1c05ea9db6bc42c/integtest/minimal_system_quick_test.py#L9)
 - [tpg_state_collection_test.py](https://github.com/DUNE-DAQ/daqsystemtest/blob/e61e6b89c957fdfa957f93e6c1c05ea9db6bc42c/integtest/tpg_state_collection_test.py#L9)

The user can run the tests in a single line as
```bash
daqsystemtest_integtest_bundle.sh -k 'minimal_system_quick_test.py|tpstream_writing_test.py'
```

### Common problems 

Usual test session command, running in batch mode with FSM transitions:
```bash
drunc-unified-shell ssh-standalone config/daqsystemtest/example-configs.data.xml local-1x1-config pawel
```

Note that when the `daqsystemtest_integtest_bundle.sh` is run, there are limitations to the disk on which the user is running. At the time of running the instructions, it was not possible to run any of the tests on the host due to insufficient space, resulting in the following errors
```
🚨 Problem(s) found in logfile /tmp/pytest-of-pmp115/pytest-4/run4/log_pmp115_readout_tp-stream-writer.txt:
2026-Feb-05 12:13:48,338 ERROR [void dunedaq::dfmodules::TPStreamWriterModule::do_start(const dunedaq::appfwk::DAQModule::CommandData_t&) at /tmp/root/spack-stage/spack-stage-dfmodules-NB_DEV_260205_A9-ilrm27r3a7sd3iemlyemlejptqvvmw5c/spack-src/plugins/TPStreamWriterModule.cpp:134] Unable to start run 101. DAQModule: tpwriter-1

        was caused by: 2026-Feb-05 12:13:48,338 ERROR [virtual void dunedaq::dfmodules::HDF5DataStore::prepare_for_run(dunedaq::daqdataformats::run_number_t, bool) at /tmp/root/spack-stage/spack-stage-dfmodules-NB_DEV_260205_A9-ilrm27r3a7sd3iemlyemlejptqvvmw5c/spack-src/plugins/HDF5DataStore.hpp:334] There is insufficient free space on the disk associated with output file path "./". There are 933683200 bytes free, and the required minimum is 4294967296 bytes based on the configured maximum size of a single file. DAQModule: default_tp_store_conf

2026-Feb-05 12:13:48,340 ERROR [void dunedaq::cmdlib::CommandFacility::handle_command(const dunedaq::cmdlib::cmdobj_t&, dunedaq::cmdlib::cmd::CommandReply) at /tmp/root/spack-stage/spack-stage-cmdlib-NB_DEV_260205_A9-2ax46w5goliiankpgzntg5zfyyqx3qkk/spack-src/src/CommandFacility.cpp:64] Execution of command failed: Caught ers::Issue

        was caused by: 2026-Feb-05 12:13:48,339 ERROR [void dunedaq::appfwk::DAQModuleManager::execute(const std::string&, const dunedaq::appfwk::DAQModule::CommandData_t&) at /tmp/root/spack-stage/spack-stage-appfwk-NB_DEV_260205_A9-psy5ctepwekhgzaj2ftnwcw457jlfq6b/spack-src/src/DAQModuleManager.cpp:441] Command start was not executed correctly by: tpwriter-1, 
```

To mitigate these issues, the target directory of the generated data files should be changed. It is recommended to perform the following steps
```bash
mkdir /vols/dune/<YOUR IC HEP CLUSTER USERNAME>
```
as this is the data pool where DUNE developers working on the IC HEP cluster are expected to keep their files. I also tested with installing the full software environment there, but this led to similar errors.

Once you have a volume storage on the `dune` volume mount, the path of the generated data files can be changed with the following steps
```bash
# starting in the work area sourcecode directory
git clone git@github.com:DUNE-DAQ/daqsystemtest.git
dbt-build
dbt-workarea-env
```
Once this is done, you can manually change the target path of the tests by editing `daqsystemtest/config/daqsystemtest/moduleconfs.data.xml`, changing the path within the following block
```
<obj class="DataStoreConf" id="default">
 <attr name="type" type="string" val="HDF5DataStore"/>
 <attr name="directory_path" type="string" val="."/>
 <attr name="mode" type="enum" val="all-per-file"/>
 <attr name="max_file_size" type="u64" val="4294967296"/>
 <attr name="disable_unique_filename_suffix" type="bool" val="0"/>
 <attr name="free_space_safety_factor" type="s32" val="5"/>
 <rel name="file_layout_params" class="HDF5FileLayoutParams" id="default"/>
 <rel name="filename_params" class="FilenameParams" id="default"/>
</obj>
```
Here you should change the line 
```
 <attr name="directory_path" type="string" val="."/>
```
to 
```
 <attr name="directory_path" type="string" val="/vols/dune/<YOUR IC HEP CLUSTER USERNAME>/"/>
```
