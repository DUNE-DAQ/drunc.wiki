# `process_manager`
This app is responsible for the `drunc` processes, with the available process commands defined in [Available commands](#Available-commands).

## Configurations
To boot a process manager, you will need to choose the most appropriate `process_manager` configuration that applies to the use case. The configurations that are packaged with `drunc` are defined in `drunc/src/data/process_manager/`, which are
 - `ssh-standalone.json` - `ssh` based standalone implementation without a kafka feed
 - `ssh-kafka.json` - `ssh` based implementation with `kafka` for message broadcasting
 - `ssh-CERN-kafka.json` - `ssh` based implementation with `kafka` service running at ENH1
 - `k8s.json` - `kubernetes` implementation (not recommended unless you are an expert user)
This is also the appropriate place to define new `process_manager` configurations should they be necessary.

## Spawning a standalone `process_manager`
... goes as
```bash
(dbt) [pplesnia@np04-srv-019 drunc]$ drunc-process-manager file://src/drunc/data/process_manager/ssh-standalone.json 
Using 'file://src/drunc/data/process_manager/ssh-standalone.json' as the ProcessManager configuration
Starting 'SSHProcessManager'
[12:43:26] INFO     "BroadcastSenderConfHandler": None                                                                                                                                                  configuration.py:25
           INFO     "Controller": DummyAuthoriser ready                                                                                                                                              dummy_authoriser.py:13
ProcessManager was started on np04-srv-019:10054
```
Once this is done, you will not be able to send commands to the process from the current shell with the `process_manager` acting in the foreground. To interact with a standalone instance of `process_manager` you will need to [connect to it](https://google.co.uk). #FIXME

## Connecting to a standalone `process_manager`
... is done directly with the address of the process manager
```bash
drunc-process-manager-shell grpc://localhost:10054
```

## Available commands
All the `test-session` examples provided in this section come from the `test-session` defined in the `appmodel` repository in `test/config/test-session.data.xml`.
### `boot`
Spawns the DAQ system processes defined in a system configuration file.
Required arguments (in this order):
 - `boot_configuration`: Path to the system configuration file (written in `OKS`).
 - `session_name`: Name of the session defined in the system configuration file.

Optional arguments:
 - `--no-override-logs/--override-logs`: Decides whether to override the logs, if `--override-logs` is used the log filenames will not include a timestamp, otherwise if `--no-overrride-logs` is the log filenames will include a timestamp. By default, the logs are overwritten.
 - `-l/--log-level`: Sets the log level.
 - `-u/--user`: Assigns an owner to the spawned processes, default is `$USER`.

Caveats:

Note that in case you are running without a `DUNE-DAQ` environment, the `OKS` configuration type will not work. You will not be able to generate configuration files, however, you may be able to `boot` processes if the system configuration points to a valid DUNE-DAQ environment in the target host.

Also, note that you will not be able to start the connectivity server. This command will throw if you use a configuration generated with the `boot.start_connectivity_server` set to true.

It is most likely impossible to specify a `user` different from the one that is running the `process_manager`, simply because that user will likely not have the ssh keys necessary to ssh on a different host as a different user.

`test-session` output
```bash
drunc-unified-shell > boot test/config/test-session.data.xml test-session
test/config/test-session.data.xml
[13:51:03] INFO     "_convert_oks_to_boot_request":                                                                                                                 process_manager_driver.py:35
                    /cvmfs/dunedaq-development.opensciencegrid.org/nightly/NB_DEV_240805_A9/spack-0.22.0/opt/spack/linux-almalinux9-x86_64/gcc-12.1.0/appmodel-NB_D                             
                    EV_240805_A9-ogm7fojt4qcerq2dcitwso2o3mmpld2y/share/test/config/test-session.data.xml                                                                                       
           INFO     "collect_apps": Ignoring disabled app ru-02                                                                                                                 oks_parser.py:95
           INFO     "collect_apps": Ignoring disabled app ru-03                                                                                                                 oks_parser.py:95
           INFO     "process_manager_driver": RTE script was not supplied in the OKS configuration, using the one from local enviroment instead                     process_manager_driver.py:82
[13:51:03] INFO     "ssh-process-manager": Booting user: "pplesnia"                                                                                                   ssh_process_manager.py:220
                    session: "test-session"                                                                                                                                                     
                    name: "root-controller"                                                                                                                                                     
                    tree_id: "1.0.0"                                                                                                                                                            
                                                                                                                                                                                                
[13:51:05] INFO     "ssh-process-manager": Booted root-controller uid: cf065ee1-f2b2-4225-943c-ff807250fbe7                                                           ssh_process_manager.py:299
'root-controller' (cf065ee1-f2b2-4225-943c-ff807250fbe7) process started
[13:51:05] INFO     "process_manager_driver": RTE script was not supplied in the OKS configuration, using the one from local enviroment instead                     process_manager_driver.py:82
           INFO     "ssh-process-manager": Booting user: "pplesnia"                                                                                                   ssh_process_manager.py:220
                    session: "test-session"                                                                                                                                                     
                    name: "ru-controller"                                                                                                                                                       
                    tree_id: "1.1.0"                                                                                                                                                            
                                                                                                                                                                                                
           INFO     "ssh-process-manager": Booted ru-controller uid: 4420ec36-8794-49c2-bdf3-4c77d4db6704                                                             ssh_process_manager.py:299
'ru-controller' (4420ec36-8794-49c2-bdf3-4c77d4db6704) process started
           INFO     "process_manager_driver": RTE script was not supplied in the OKS configuration, using the one from local enviroment instead                     process_manager_driver.py:82
           INFO     "ssh-process-manager": Booting user: "pplesnia"                                                                                                   ssh_process_manager.py:220
                    session: "test-session"                                                                                                                                                     
                    name: "ru-01"                                                                                                                                                               
                    tree_id: "1.1.1"                                                                                                                                                            
                                                                                                                                                                                                
           INFO     "ssh-process-manager": Booted ru-01 uid: 1d0ae4aa-d6dc-49cc-a8a1-0f69a0ad44c3                                                                     ssh_process_manager.py:299
'ru-01' (1d0ae4aa-d6dc-49cc-a8a1-0f69a0ad44c3) process started
           INFO     "process_manager_driver": RTE script was not supplied in the OKS configuration, using the one from local enviroment instead                     process_manager_driver.py:82
           INFO     "ssh-process-manager": Booting user: "pplesnia"                                                                                                   ssh_process_manager.py:220
                    session: "test-session"                                                                                                                                                     
                    name: "df-controller"                                                                                                                                                       
                    tree_id: "1.2.0"                                                                                                                                                            
                                                                                                                                                                                                
           INFO     "ssh-process-manager": Booted df-controller uid: f751ae2d-b73b-41f7-b828-2e449abccbf9                                                             ssh_process_manager.py:299
'df-controller' (f751ae2d-b73b-41f7-b828-2e449abccbf9) process started
           INFO     "process_manager_driver": RTE script was not supplied in the OKS configuration, using the one from local enviroment instead                     process_manager_driver.py:82
           INFO     "ssh-process-manager": Booting user: "pplesnia"                                                                                                   ssh_process_manager.py:220
                    session: "test-session"                                                                                                                                                     
                    name: "tp-stream-writer"                                                                                                                                                    
                    tree_id: "1.2.1"                                                                                                                                                            
                                                                                                                                                                                                
           INFO     "ssh-process-manager": Booted tp-stream-writer uid: ad256cc8-6974-4d85-9760-0da9f93288fa                                                          ssh_process_manager.py:299
'tp-stream-writer' (ad256cc8-6974-4d85-9760-0da9f93288fa) process started
           INFO     "process_manager_driver": RTE script was not supplied in the OKS configuration, using the one from local enviroment instead                     process_manager_driver.py:82
           INFO     "ssh-process-manager": Booting user: "pplesnia"                                                                                                   ssh_process_manager.py:220
                    session: "test-session"                                                                                                                                                     
                    name: "dfo-01"                                                                                                                                                              
                    tree_id: "1.2.2"                                                                                                                                                            
                                                                                                                                                                                                
           INFO     "ssh-process-manager": Booted dfo-01 uid: 4c8e3e29-2af6-46dc-81ac-427d579d9f99                                                                    ssh_process_manager.py:299
'dfo-01' (4c8e3e29-2af6-46dc-81ac-427d579d9f99) process started
           INFO     "process_manager_driver": RTE script was not supplied in the OKS configuration, using the one from local enviroment instead                     process_manager_driver.py:82
           INFO     "ssh-process-manager": Booting user: "pplesnia"                                                                                                   ssh_process_manager.py:220
                    session: "test-session"                                                                                                                                                     
                    name: "df-01"                                                                                                                                                               
                    tree_id: "1.2.3"                                                                                                                                                            
                                                                                                                                                                                                
           INFO     "ssh-process-manager": Booted df-01 uid: 1946c485-4d1e-467a-b111-9ee5a160afb2                                                                     ssh_process_manager.py:299
'df-01' (1946c485-4d1e-467a-b111-9ee5a160afb2) process started
           INFO     "process_manager_driver": RTE script was not supplied in the OKS configuration, using the one from local enviroment instead                     process_manager_driver.py:82
           INFO     "ssh-process-manager": Booting user: "pplesnia"                                                                                                   ssh_process_manager.py:220
                    session: "test-session"                                                                                                                                                     
                    name: "df-02"                                                                                                                                                               
                    tree_id: "1.2.4"                                                                                                                                                            
                                                                                                                                                                                                
           INFO     "ssh-process-manager": Booted df-02 uid: 35b59256-b4db-4645-b05c-fef5750c5282                                                                     ssh_process_manager.py:299
'df-02' (35b59256-b4db-4645-b05c-fef5750c5282) process started
           INFO     "process_manager_driver": RTE script was not supplied in the OKS configuration, using the one from local enviroment instead                     process_manager_driver.py:82
           INFO     "ssh-process-manager": Booting user: "pplesnia"                                                                                                   ssh_process_manager.py:220
                    session: "test-session"                                                                                                                                                     
                    name: "trg-controller"                                                                                                                                                      
                    tree_id: "1.3.0"                                                                                                                                                            
                                                                                                                                                                                                
           INFO     "ssh-process-manager": Booted trg-controller uid: 237fe815-e71c-4399-a7c9-a9b0e5218980                                                            ssh_process_manager.py:299
'trg-controller' (237fe815-e71c-4399-a7c9-a9b0e5218980) process started
           INFO     "process_manager_driver": RTE script was not supplied in the OKS configuration, using the one from local enviroment instead                     process_manager_driver.py:82
           INFO     "ssh-process-manager": Booting user: "pplesnia"                                                                                                   ssh_process_manager.py:220
                    session: "test-session"                                                                                                                                                     
                    name: "tc-maker-1"                                                                                                                                                          
                    tree_id: "1.3.1"                                                                                                                                                            
                                                                                                                                                                                                
           INFO     "ssh-process-manager": Booted tc-maker-1 uid: c71b44aa-bd65-41d4-aea4-d721ff7199fb                                                                ssh_process_manager.py:299
'tc-maker-1' (c71b44aa-bd65-41d4-aea4-d721ff7199fb) process started
           INFO     "process_manager_driver": RTE script was not supplied in the OKS configuration, using the one from local enviroment instead                     process_manager_driver.py:82
           INFO     "ssh-process-manager": Booting user: "pplesnia"                                                                                                   ssh_process_manager.py:220
                    session: "test-session"                                                                                                                                                     
                    name: "mlt"                                                                                                                                                                 
                    tree_id: "1.3.2"                                                                                                                                                            
                                                                                                                                                                                                
           INFO     "ssh-process-manager": Booted mlt uid: ea32b6f0-afea-4c18-b2cc-6a4ca488f637                                                                       ssh_process_manager.py:299
'mlt' (ea32b6f0-afea-4c18-b2cc-6a4ca488f637) process started
           INFO     "process_manager_driver": RTE script was not supplied in the OKS configuration, using the one from local enviroment instead                     process_manager_driver.py:82
           INFO     "ssh-process-manager": Booting user: "pplesnia"                                                                                                   ssh_process_manager.py:220
                    session: "test-session"                                                                                                                                                     
                    name: "hsi-to-tc-app"                                                                                                                                                       
                    tree_id: "1.3.3"                                                                                                                                                            
                                                                                                                                                                                                
           INFO     "ssh-process-manager": Booted hsi-to-tc-app uid: 0700337b-8d28-4a7a-ae73-9d4842e995d7                                                             ssh_process_manager.py:299
'hsi-to-tc-app' (0700337b-8d28-4a7a-ae73-9d4842e995d7) process started
           INFO     "process_manager_driver": RTE script was not supplied in the OKS configuration, using the one from local enviroment instead                     process_manager_driver.py:82
           INFO     "ssh-process-manager": Booting user: "pplesnia"                                                                                                   ssh_process_manager.py:220
                    session: "test-session"                                                                                                                                                     
                    name: "hsi-controller"                                                                                                                                                      
                    tree_id: "1.4.0"                                                                                                                                                            
                                                                                                                                                                                                
           INFO     "ssh-process-manager": Booted hsi-controller uid: 0fc75f5d-3c0b-4999-bec7-ed8b4af3a303                                                            ssh_process_manager.py:299
'hsi-controller' (0fc75f5d-3c0b-4999-bec7-ed8b4af3a303) process started
           INFO     "process_manager_driver": RTE script was not supplied in the OKS configuration, using the one from local enviroment instead                     process_manager_driver.py:82
           INFO     "ssh-process-manager": Booting user: "pplesnia"                                                                                                   ssh_process_manager.py:220
                    session: "test-session"                                                                                                                                                     
                    name: "hsi-01"                                                                                                                                                              
                    tree_id: "1.4.1"                                                                                                                                                            
                                                                                                                                                                                                
           INFO     "ssh-process-manager": Booted hsi-01 uid: 8b9b70ce-e3d7-4462-9beb-08865eecd668                                                                    ssh_process_manager.py:299
'hsi-01' (8b9b70ce-e3d7-4462-9beb-08865eecd668) process started
           INFO     "process_manager_driver": RTE script was not supplied in the OKS configuration, using the one from local enviroment instead                     process_manager_driver.py:82
           INFO     "ssh-process-manager": Booting user: "pplesnia"                                                                                                   ssh_process_manager.py:220
                    session: "test-session"                                                                                                                                                     
                    name: "local-connection-server"                                                                                                                                             
                    tree_id: "1.0.1"                                                                                                                                                            
                                                                                                                                                                                                
           INFO     "ssh-process-manager": Booted local-connection-server uid: 5671759a-4863-4ce9-aa2a-07d23d51bc72                                                   ssh_process_manager.py:299
'local-connection-server' (45701742-4076-43b9-bcf1-2637ce42aa3a) process started
Controller endpoint is 'localhost:3333'
Connecting this shell to it...
⠴ timeout ━━━━━━━━━━━━━━╺━━━━━━━━━━━━━━━━━━━━━━━━━ 0:00:39 0:00:21
[13:51:27] INFO     "unified": localhost:3333 is 'root-controller.test-session' (name.session), starting listening...                                                         shell_utils.py:284
Connected to the controller
root-controller.test-session's children 👪: ['ru-controller', 'df-controller', 'trg-controller', 'hsi-controller']
           INFO     "unified": Taking control of the controller as token: "pplesnia-token"                                                                                    shell_utils.py:284
                    user_name: "pplesnia"                                                                                                                                                       
Current FSM status is initial. Available transitions are conf terminate
```

### `ps`
Lists running processes.

There are no mandatory arguments. This command will by default list all the processes from any session, with any name, spawned by any user, and with any UUID as long as its under the management of the current instance of `process_manger`.

Options are:
 - `--long-format/-l`: get a long listing format.
 - `--session/-s`: list processes from a specific session.
 - `--name/-n`: list processes with a specific name.
 - `--user/-u`: list processes from a specific user.
 - `--uuid`: list processes with a specific unique identifier.

All options aside from `--long-format/-l` can be repeated as option-value pairs e.g. `ps --uuid <ID1> --uuid <ID2>`  and can be mixed e.g. `ps --uuid <ID> -n <name>`. Regex is supported.

`test-session` output after running `boot` only:
```bash
drunc-unified-shell > ps
                                                      Processes running                                                       
┏━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━┳━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━┳━━━━━━━━━━━┓
┃ session      ┃ friendly name             ┃ user     ┃ host      ┃ uuid                                 ┃ alive ┃ exit-code ┃
┡━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━╇━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━╇━━━━━━━━━━━┩
│ test-session │ root-controller           │ pplesnia │ localhost │ cf065ee1-f2b2-4225-943c-ff807250fbe7 │ True  │ 0         │
│ test-session │   local-connection-server │ pplesnia │ localhost │ 5671759a-4863-4ce9-aa2a-07d23d51bc72 │ True  │ 0         │
│ test-session │   ru-controller           │ pplesnia │ localhost │ 4420ec36-8794-49c2-bdf3-4c77d4db6704 │ True  │ 0         │
│ test-session │     ru-01                 │ pplesnia │ localhost │ 1d0ae4aa-d6dc-49cc-a8a1-0f69a0ad44c3 │ True  │ 0         │
│ test-session │   df-controller           │ pplesnia │ localhost │ f751ae2d-b73b-41f7-b828-2e449abccbf9 │ True  │ 0         │
│ test-session │     tp-stream-writer      │ pplesnia │ localhost │ ad256cc8-6974-4d85-9760-0da9f93288fa │ True  │ 0         │
│ test-session │     dfo-01                │ pplesnia │ localhost │ 4c8e3e29-2af6-46dc-81ac-427d579d9f99 │ True  │ 0         │
│ test-session │     df-01                 │ pplesnia │ localhost │ 1946c485-4d1e-467a-b111-9ee5a160afb2 │ True  │ 0         │
│ test-session │     df-02                 │ pplesnia │ localhost │ 35b59256-b4db-4645-b05c-fef5750c5282 │ True  │ 0         │
│ test-session │   trg-controller          │ pplesnia │ localhost │ 237fe815-e71c-4399-a7c9-a9b0e5218980 │ True  │ 0         │
│ test-session │     tc-maker-1            │ pplesnia │ localhost │ c71b44aa-bd65-41d4-aea4-d721ff7199fb │ True  │ 0         │
│ test-session │     mlt                   │ pplesnia │ localhost │ ea32b6f0-afea-4c18-b2cc-6a4ca488f637 │ True  │ 0         │
│ test-session │     hsi-to-tc-app         │ pplesnia │ localhost │ 0700337b-8d28-4a7a-ae73-9d4842e995d7 │ True  │ 0         │
│ test-session │   hsi-controller          │ pplesnia │ localhost │ 0fc75f5d-3c0b-4999-bec7-ed8b4af3a303 │ True  │ 0         │
│ test-session │     hsi-01                │ pplesnia │ localhost │ 8b9b70ce-e3d7-4462-9beb-08865eecd668 │ True  │ 0         │
└──────────────┴───────────────────────────┴──────────┴───────────┴──────────────────────────────────────┴───────┴───────────┘
```

### `kill`
Kills processes and frees their memory. `kill`ed processes will not appear with `ps`.

There are no mandatory arguments. This command will by default not kill anything.

Options are:
 - `--session/-s`: kill processes from a specific session.
 - `--name/-n`: kill processes with a specific name.
 - `--user/-u`: kill processes from a specific user.
 - `--uuid`: kill processes with a specific unique identifier.

All options can be repeated as option-value pairs e.g. `kill --uuid <ID1> --uuid <ID2>` and can be mixed e.g. `kill --uuid <ID> -n <name>`. Regex is supported.

`test-session` output after running `boot` only:
```bash
drunc-unified-shell > kill -n mlt --uuid 0700337b-8d28-4a7a-ae73-9d4842e995d7
[13:19:27] INFO     "ssh-process-manager": Killing                                                                                                                                               ssh_process_manager.py:416
           WARNING  "ssh-process-manager": Killing all the known processes before exiting                                                                                                        ssh_process_manager.py:418
           INFO     "process_manager": Sending signal 'Signals.SIGQUIT' to 'ea32b6f0-afea-4c18-b2cc-6a4ca488f637'                                                                                 ssh_process_manager.py:95
           INFO     "ssh-process-manager": Process 'mlt' (session: 'test-session', user: 'pplesnia') process exited with exit code 255                                                           ssh_process_manager.py:198
[13:19:28] INFO     "process_manager": Sending signal 'Signals.SIGQUIT' to '0700337b-8d28-4a7a-ae73-9d4842e995d7'                                                                                 ssh_process_manager.py:95
           INFO     "ssh-process-manager": Process 'hsi-to-tc-app' (session: 'test-session', user: 'pplesnia') process exited with exit code 255                                                 ssh_process_manager.py:198
                                                    Killed process                                                    
┏━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━┳━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━┳━━━━━━━━━━━┓
┃ session      ┃ friendly name     ┃ user     ┃ host      ┃ uuid                                 ┃ alive ┃ exit-code ┃
┡━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━╇━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━╇━━━━━━━━━━━┩
│ test-session │     mlt           │ pplesnia │ localhost │ ea32b6f0-afea-4c18-b2cc-6a4ca488f637 │ False │ 255       │
│ test-session │     hsi-to-tc-app │ pplesnia │ localhost │ 0700337b-8d28-4a7a-ae73-9d4842e995d7 │ False │ 255       │
└──────────────┴───────────────────┴──────────┴───────────┴──────────────────────────────────────┴───────┴───────────┘
```

### `flush`
Removes dead processes from `process_manager` memory, effectively rendering them not restartable and not appearing in `ps`.

There are no mandatory arguments. This command will by default flush all the dead processes.

Options are:
 - `--session/-s`: flush processes from a specific session.
 - `--name/-n`: flush processes with a specific name.
 - `--user/-u`: flush processes from a specific user.
 - `--uuid`: flush processes with a specific unique identifier.

All options can be repeated as option-value pairs e.g. `flush --uuid <ID1> --uuid <ID2>` and can be mixed e.g. `flush --uuid <ID> -n <name>`. Regex is supported.

`test-session` output after running `boot` and killing `tc-maker-1`
```bash
drunc-unified-shell > flush -n tc-maker-1
                                                  Flushed process                                                  
┏━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━┳━━━━━━━━━━┳━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━┳━━━━━━━━━━━┓
┃ session      ┃ friendly name  ┃ user     ┃ host      ┃ uuid                                 ┃ alive ┃ exit-code ┃
┡━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━╇━━━━━━━━━━╇━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━╇━━━━━━━━━━━┩
│ test-session │     tc-maker-1 │ pplesnia │ localhost │ c71b44aa-bd65-41d4-aea4-d721ff7199fb │ False │ 143       │
└──────────────┴────────────────┴──────────┴───────────┴──────────────────────────────────────┴───────┴───────────┘
```
`test-session` output after running `boot` and killing `tp-stream-writer` and `df-01`
```bash
drunc-unified-shell > flush
                                                     Flushed process                                                     
┏━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━┳━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━┳━━━━━━━━━━━┓
┃ session      ┃ friendly name        ┃ user     ┃ host      ┃ uuid                                 ┃ alive ┃ exit-code ┃
┡━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━╇━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━╇━━━━━━━━━━━┩
│ test-session │     tp-stream-writer │ pplesnia │ localhost │ ad256cc8-6974-4d85-9760-0da9f93288fa │ False │ 143       │
│ test-session │     df-01            │ pplesnia │ localhost │ 1946c485-4d1e-467a-b111-9ee5a160afb2 │ False │ 143       │
└──────────────┴──────────────────────┴──────────┴───────────┴──────────────────────────────────────┴───────┴───────────┘
```

### `restart`
Restarts a `process_manager` process. If the process is alive, it `kill`s it and `boot`s it again.

There are no mandatory arguments. `process_manager` will ensure that you are restarting one and only one process. The `CLI` will check that you have provided at least one option below.

Options are:
 - `--session/-s`: restart processes from a specific session.
 - `--name/-n`: restart processes with a specific name.
 - `--user/-u`: restart processes from a specific user.
 - `--uuid`: restart processes with a specific unique identifier.

Options cannot be repeated. Applications are `restart`ed individually.

`test-session` output after running `boot` only:
```bash
drunc-unified-shell > restart --uuid 4c8e3e29-2af6-46dc-81ac-427d579d9f99
[13:35:44] INFO     "ssh-process-manager": Booting user: "pplesnia"                                                                                                                              ssh_process_manager.py:220
                    session: "test-session"                                                                                                                                                                                
                    name: "dfo-01"                                                                                                                                                                                         
                    hostname: "localhost"                                                                                                                                                                                  
                    tree_id: "1.2.2"                                                                                                                                                                                       
                                                                                                                                                                                                                           
           INFO     "ssh-process-manager": Process 'dfo-01' (session: 'test-session', user: 'pplesnia') process exited with exit code 255                                                        ssh_process_manager.py:198
           INFO     "ssh-process-manager": Booted dfo-01 uid: 4c8e3e29-2af6-46dc-81ac-427d579d9f99  
```

### `logs`
Prints logs from individual processes.

The `process_manager` will ensure that you are trying to fetch the logs from exactly one process. At least one of these arguments is required
 - `--session/-s`: fetch logs from the processes in the provided session.
 - `--name/-n`: fetch logs from the process with the provided name.
 - `--user/-u`: fetch logs from the processes spawned by the provided user.
 - `--uuid`: fetch logs from the process with the provided unique identifier.

The options can be repeated, but can only refer to a single process so typically options are not repeated here. Note - for `--session/-s` and `--user/-u` this choice will typically select multiple processes which `logs` will not process, and so are rarely used. 

You can also provide the following options
 - `--how-far`: how many lines to fetch.
 - `--grep`: `grep` for a specific pattern in the logs.

`test-session` output after running `boot` only 
```bash
drunc-unified-shell > logs --uuid 8b9b70ce-e3d7-4462-9beb-08865eecd668 --how-far 5
────────────────────────────────────────────────────────────────────────── 8b9b70ce-e3d7-4462-9beb-08865eecd668 logs ───────────────────────────────────────────────────────────────────────────
           INFO     "Broadcast": Propagating take_control to children                                                           broadcast_sender.py:65
           INFO     "Broadcast": Propagating take_control to children (hsi-01)                                                  broadcast_sender.py:65
           INFO     "hsi-01-rest-api-child": Ignoring command 'take_control' sent to 'hsi-01'                                    rest_api_child.py:499
           ERROR    "Broadcast": Propagating take_control to children (hsi-01) failed: 2                                        broadcast_sender.py:65
           INFO     "Broadcast": User 'controller_init_token' successfully executed 'take_control'                              broadcast_sender.py:65
───────────────────────────────────────────────────────────────────────────────────────────── End ──────────────────────────────────────────────────────────────────────────────────────────────
```

### terminate
Kills all running processes controlled by the process manager. There are no arguments required. 


## `process_manager_shell`