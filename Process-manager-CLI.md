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
 - `log_level`: controller log level (only works with `daqconf` configurations, where controller configurations are generated on the fly). Defaults to `INFO`.
 - `user`: the user that should start, defaults to the current username.

### Caveats
Note that in case you are running without a DUNE-DAQ environment, the OKS configuration type will not work. You will not be able to generate `daqconf` configuration, however, you may be able to boot processes with it, if the configuration points to a valid DUNE-DAQ environment in the target host.

Also, note that you will not be able to start the connectivity server. This command will throw if you use a configuration generated with the `boot.start_connectivity_server` set to true.

##
