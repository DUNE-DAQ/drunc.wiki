This assumes you are fmiliar with running drunc with the unified shell locally, including the various concepts of running drunc and the relevant controls. 


## Set up the virtual environment

Once you have set up drunc, in the working directory root run 

```
source env.sh
```

See [here](https://github.com/DUNE-DAQ/drunc/wiki/Running-drunc-fddaq-v5.1.0) for more details. 



## Working flow and principle

With the release of 5.7.0, the process manager is ready for use as a service. This means three new features are available: running the run control with
- multiple shells
- multiple hosts
- multiple users

The working principle is summarised in the following figure


<img width="1005" height="568" alt="Screenshot 2026-09-16 at 11 11 09" src="https://github.com/user-attachments/assets/eaef74f2-5890-4e31-b036-2ab5238a5b18" />



See the [relevant talk](https://indico.fnal.gov/event/75111/#9-round-table-control) for more information






## Running drunc in different shells

Note due to the above working principle, there are a few caveats that need to be observed for successful use. 
- PM instances can be run from most places 
- the shell user must be run from an area with rw permissions that allow the PM supersuer access to the directory
The users should be informed by `drunc` if there are any issues with accessing these directories. 

**Setting up the process manager**

```
drunc-process-manager ssh-CERN-kafka 50000
```

Note that this will spawn a process manager with the current host (in this case, `np04-srv-028`) and assign port `50000` to it. 

**Running a process manager shell**

This will connect to the process manager instance as defined above

```
drunc-process-manager-shell grpc://np04-srv-028:50000
```

An example of booting can be done as follows
```
boot config/daqsystemtest/example-configs.data.xml ehn1-local-1x1-config test-ehn1
```

Note that all process manager commands here will have no default sessions, so they will need to be specified. Eg to call a log, by default you will have to do

```
logs -s [session name] -n [app name]
```


**Running a unified shell**
This will connect to the process manager instance as defined above

```
drunc-unified-shell grpc://np04-srv-028:50000 config/daqsystemtest/example-configs.data.xml ehn1-local-1x1-config emir-enh3-3 
```

And then booting is as usual with `boot`. 

Note that since a unified shell is directly attached to a session, the session name does not need to be speficied in any process manager related comments. Eg this will work

```
logs -n [app name]
```

**Running a controller instance and shell**
Unsupported for now 
