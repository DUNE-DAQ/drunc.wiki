# Process manager CLI

## Starting
... can be done directly with the address of the process manager
```bash
drunc-process-manager-shell np04-srv-019:10054
```

One can also supply the `--log-level` and whether CLI traceback should be rendered (`--traceback`).

## Booting processes
This is done with the `boot` command.

It takes the following arguments (in this order):
 - `conf_type`: this has to be either `daqconf`, `OKS` or `drunc`,
 - `boot_configuration`: the path where the configuration can be found,
 - `session_name`: the name of the session.

Options are:
 - `--log_level/-l`: controller log level (only works with `daqconf` configurations, where controller configurations are generated on the fly). Defaults to `INFO`.
 - `--user/-u`: the user that should start, defaults to the current username.

### Caveats
Note that in case you are running without a DUNE-DAQ environment, the OKS configuration type will not work. You will not be able to generate `daqconf` configuration, however, you may be able to boot processes with it, if the configuration points to a valid DUNE-DAQ environment in the target host.

Also, note that you will not be able to start the connectivity server. This command will throw if you use a configuration generated with the `boot.start_connectivity_server` set to true.

It is most likely impossible to specify a `user` different from the one that is running the process manager, simply because that user will likely not have the ssh keys necessary to ssh on a different host as a different user.

## ps
This command list processes.

There are no arguments. This command will by default list all the processes.

Options are:
 - `--long-format/-l`: get a long listing format.
 - `--session/-s`: list processes from a specific session (defaults to all sessions).
 - `--name/-n`: list processes with a specific name (defaults to any name), one can specify many names by repeating the argument and by using regexes.
 - `--user/-u`: list processes from a specific user.
 - `--uuid`: list processes with a specific unique identifier, one can repeat this argument to select many process uuid.

## kill
This command kills processes.

There are no arguments. This command will by default not kill anything.

Options are:
 - `--session/-s`: kill processes from a specific session (defaults to all sessions).
 - `--name/-n`: kill processes with a specific name (defaults to any name), one can specify many names by repeating the argument and by using regexes.
 - `--user/-u`: kill processes from a specific user.
 - `--uuid`: kill processes with a specific unique identifier, one can repeat this argument to select many process uuid.

## flush
This command removes dead processes from the memory of the process manager, effectively rendering them not restartable and not appearing in ps.

There are no arguments. This command will by default flush all the dead processes.

Options are:
 - `--session/-s`: flush processes from a specific session (defaults to all sessions).
 - `--name/-n`: flush processes with a specific name (defaults to any name), one can specify many names by repeating the argument and by using regexes.
 - `--user/-u`: flush processes from a specific user.
 - `--uuid`: flush processes with a specific unique identifier, one can repeat this argument to select many process uuid.

## restart
This command restarts a process handled by the process manager. If the process is not dead, it kills it and boots it again.

There are no arguments. The process manager will ensure that you are restarting one and only one process. The CLI will check that you have provided at least one option below.

Options are:
 - `--session/-s`: restart processes from a specific session (defaults to all sessions).
 - `--name/-n`: restart processes with a specific name (defaults to any name), one can specify many names by repeating the argument and by using regexes.
 - `--user/-u`: restart processes from a specific user.
 - `--uuid`: restart processes with a specific unique identifier, one can repeat this argument to select many process uuid.

## logs
This command prints out logs from a specific process.

There are no arguments. The process manager will ensure that you are trying to fetch the logs from one and only one process. The CLI will check that you have provided at least one of the query option below.

Options are:
 - `--session/-s`: get the logs from processes from a specific session (defaults to all sessions).
 - `--name/-n`: get the logs from processes with a specific name (defaults to any name), one can specify many names by repeating the argument and by using regexes.
 - `--user/-u`: get the logs from processes from a specific user.
 - `--uuid`: get the logs from processes with a specific unique identifier, one can repeat this argument to select many process uuid.

Additionally, you can provide the following options:
 - `--how-far`: How many lines one wants in the past.
 - `--grep`: To grep a specific pattern in the logs.