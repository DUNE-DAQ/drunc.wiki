# Setup

You need to first set up an OKS nightly. Instructions for that are given [here](https://github.com/DUNE-DAQ/oksconfgen/wiki/Setting-up-a-dunedaq-v5.0.0-Development-Area), you can follow the instructions until step 3.

You will need the branch `plasorak/drunc-integ` of `appdal` and `coredal`.

Next clone and install `drunc` (better to do that in the `<work_dir>` described in the step above):
```bash
git@github.com:DUNE-DAQ/drunc.git -b feature/OKS
cd drunc
pip install -e .
```

# Running
Next, you will need 2 terminal windows, one which runs the process manager, the other one a command line interface to it and to the controllers.

## Shell #1 Process manager
```bash
drunc-process-manager file:///path/to/drunc/data/process-manager.json
```
Where `/path/to/drunc/data/process-manager.json` points to [this file](https://github.com/DUNE-DAQ/drunc/blob/develop/data/process-manager.json) that you have just checked out.


## Shell #2 UI
```bash
drunc-unified-shell grpc://host:10054
```
Where `host` is the host on which Shell #1 is running.

Once there, you can boot:
```
drunc-unified-shell > boot oksconfig test/config/test-session.data.xml test-session
```

This `test/config/test-session.data.xml` is either a file that exists in `$PWD` or a file in `$DUNEDAQ_SHARED_PATH` (with a priority on the former).

This will result in many controllers (including the main, `root-segment` controller) not working, because some of the applications don't work.

### Listing apps
You can list all the apps with `ps`:
```bash
drunc-unified-shell > ps
[17:04:30] INFO     "Broadcast": 'COMMAND_EXECUTION_SUCCESS' User 'plasorak'      kafka_stdout_broadcast_handler.py:83
                    successfully executed 'ps'
                                            Processes running
┏━━━━━━━━━━━━━━┳━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━┳━━━━━━━━━━━┓
┃ session      ┃ user     ┃ friendly name    ┃ uuid                                 ┃ alive ┃ exit-code ┃
┡━━━━━━━━━━━━━━╇━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━╇━━━━━━━━━━━┩
│ test-session │ plasorak │ root-controller  │ 1a8fe015-0ff6-42b4-b5cc-3d7a8eef2e45 │ False │ 0         │
│ test-session │ plasorak │ ru-controller    │ e84d3a4e-f67b-4614-bb8b-537234ff763b │ True  │ 0         │
│ test-session │ plasorak │ ru-01            │ 45ef9a63-b205-49a9-b2b3-0b83579169a6 │ False │ 134       │
│ test-session │ plasorak │ df-controller    │ 3e600302-5e4e-43d8-8b6b-f63b7b4cdce4 │ False │ 0         │
│ test-session │ plasorak │ df-01            │ 547d777f-4f26-47c8-8570-b0fafc733b25 │ True  │ 0         │
│ test-session │ plasorak │ dfo-01           │ de3a423f-62fc-4438-b3bf-2f7a524bfd9f │ True  │ 0         │
│ test-session │ plasorak │ tp-stream-writer │ 4a0a04ad-e3ee-4ba1-bc50-d0bd503ccdb2 │ False │ 0         │
│ test-session │ plasorak │ trg-controller   │ faeea952-0eb8-4c0f-916a-ee9819ece370 │ False │ 0         │
│ test-session │ plasorak │ mlt              │ dc01bcd2-1a4e-4b9b-a786-0ddd3b7abfb9 │ False │ 0         │
└──────────────┴──────────┴──────────────────┴──────────────────────────────────────┴───────┴───────────┘
```

### Looking at the logs
... can be done with the `logs` command:
```bash
drunc-unified-shell > logs --name tp-stream-writer
───────────────────────────────────── be607301-4b6c-4d35-a0e8-323aed7b7cc7 logs ──────────────────────────────────────
2024-Mar-11 17:07:04,946 LOG [std::shared_ptr<dunedaq::opmonlib::OpmonService>
dunedaq::opmonlib::makeOpmonService(const std::string&) at
/cvmfs/dunedaq-development.opensciencegrid.org/nightly/NAB24-02-08/spack-0.20.0/opt/spack/linux-almalinux9-x86_64/gcc-
12.1.0/opmonlib-NAB24-02-08-wuc6y3w5tkp74pukl7gwozjcxuhygsyp/include/opmonlib/OpmonService.hpp:66] SERVICE =
kafka://monkafka.cern.ch:30092/opmon
2024-Mar-11 17:07:04,992 LOG [dunedaq::appfwk::ConfigurationManager::ConfigurationManager(std::string&, std::string&,
std::string&) at /nfs/home/plasorak/NAFD24-02-08-OKS/swdir/sourcecode/appfwk/src/ConfigurationManager.cpp:19]
configSpec
<oksconfig:///nfs/home/plasorak/NFD_DEV_240306_A9/swdir/sourcecode/appdal/test/config/test-session.data.xml> session
name test-session application name tp-stream-writer
[17:07:49] INFO     "Broadcast": 'COMMAND_EXECUTION_SUCCESS' User 'plasorak'      kafka_stdout_broadcast_handler.py:83
                    successfully executed 'logs'
2024-Mar-11 17:07:05,068 LOG [dunedaq::appfwk::ConfigurationManager::ConfigurationManager(std::string&, std::string&,
std::string&) at /nfs/home/plasorak/NAFD24-02-08-OKS/swdir/sourcecode/appfwk/src/ConfigurationManager.cpp:39] Failed
to get app
──────────────────────────────────────────────────────── End ─────────────────────────────────────────────────────────
```


### Killing the session
... with `kill` (to kill the applications) and `flush` (to erase them from memory, i.e. you won't be able to restart them)
```bash
kill --user plasorak
<snip>
flush
<snip>
```

# Running a working session
On the example above, only few applications booted:
```bash
runc-unified-shell > ps
[17:11:40] INFO     "Broadcast": 'COMMAND_EXECUTION_SUCCESS' User 'plasorak'      kafka_stdout_broadcast_handler.py:83
                    successfully executed 'ps'
                                            Processes running
┏━━━━━━━━━━━━━━┳━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━┳━━━━━━━━━━━┓
┃ session      ┃ user     ┃ friendly name    ┃ uuid                                 ┃ alive ┃ exit-code ┃
┡━━━━━━━━━━━━━━╇━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━╇━━━━━━━━━━━┩
│ test-session │ plasorak │ root-controller  │ 04726ca9-3fbc-473e-9f97-97767dee0453 │ False │ 0         │
│ test-session │ plasorak │ ru-controller    │ 58c5a9f7-3d1f-4916-b4c9-a135f638d7cf │ True  │ 0         │
│ test-session │ plasorak │ ru-01            │ c461b213-c25c-4675-a465-a5c671c0ee17 │ True  │ 0         │
│ test-session │ plasorak │ df-controller    │ 1f2907b1-5be3-4d44-aea3-0e771ac12a98 │ False │ 0         │
│ test-session │ plasorak │ df-01            │ 9416077c-7dc3-4062-ad09-37901864627c │ True  │ 0         │
│ test-session │ plasorak │ dfo-01           │ b8e3f06f-e54b-41fe-8a53-3a09dad77b88 │ True  │ 0         │
│ test-session │ plasorak │ tp-stream-writer │ 96c31f06-feea-4296-a5e3-5ab2eb75d21a │ False │ 0         │
│ test-session │ plasorak │ trg-controller   │ a3a318e3-91a5-4865-935c-ce5ae6d86d59 │ False │ 0         │
│ test-session │ plasorak │ mlt              │ 9d9b3316-490e-42cb-98f1-71eb0fc0cfb9 │ False │ 0         │
└──────────────┴──────────┴──────────────────┴──────────────────────────────────────┴───────┴───────────┘
drunc-unified-shell >
```

Let's remove the troublemakers. In `appdal/test/config/trigger-segment.xml` line 185 lets comment out the MLT:
```xml
<obj class="Segment" id="trg-segment">
 <rel name="applications">
  <!-- <ref class="MLTApplication" id="mlt"/> -->
 </rel>
 <rel name="controller" class="RCApplication" id="trg-controller"/>
</obj>
```
Ditto for the `tp-stream-writer` in `appdal/test/config/df-segment.xml` (line 266):
```xml
<obj class="Segment" id="df-segment">
 <rel name="applications">
  <ref class="DFApplication" id="df-01"/>
  <ref class="DFOApplication" id="dfo-01"/>
  <!-- <ref class="TPStreamWriterApplication" id="tp-stream-writer"/> -->
 </rel>
 <rel name="controller" class="RCApplication" id="df-controller"/>
</obj>
```

