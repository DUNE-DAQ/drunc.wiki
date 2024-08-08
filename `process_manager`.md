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
Prints  logs from a specific process.

There are no arguments. The process manager will ensure that you are trying to fetch the logs from one and only one process. The CLI will check that you have provided at least one of the query option below.

Options are:
 - `--session/-s`: get the logs from processes from a specific session (defaults to all sessions).
 - `--name/-n`: get the logs from processes with a specific name (defaults to any name), one can specify many names by repeating the argument and by using regexes.
 - `--user/-u`: get the logs from processes from a specific user.
 - `--uuid`: get the logs from processes with a specific unique identifier, one can repeat this argument to select many process uuid.

Additionally, you can provide the following options:
 - `--how-far`: How many lines one wants in the past.
 - `--grep`: To grep a specific pattern in the logs.


## `process_manager_shell`