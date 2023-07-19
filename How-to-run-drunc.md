You need to set up `dunedaq` with a relatively new nightly (post v4.1.0) to get the protobuf schema file generation.
Following the instructions here is a good way to do that: https://github.com/DUNE-DAQ/daqconf/wiki/Instructions-for-setting-up-an-FD-development-software-area


Then, you need to check out:
 - `druncschema` (`develop` branch)
 - `daq-cmake` (`plasorak/grpc-codegen` branch)

Do one more round to `dbt-build` and `dbt-workarea-env`.

Then, check out this package `drunc` (_not_ in the `sourcecode` area):
```bash
git@github.com:DUNE-DAQ/drunc.git
cd drunc
pip install -e .
cd ..
```

You will then need to open another terminal and source `env.sh` in your working directory (this will setup `drunc` in that terminal too).

Finally, in terminal 1:
```bash
drunc-process-manager drunc/data/process-manager.json
```

And, in terminal 2:
```bash
drunc-process-manager-shell drunc/data/process-manager.json
> boot --conf-type drunc drunc/data/controller-boot-one.json
# This last command should start 1 controller and 2 DAQ applications
# From there, you can:
> ps # shows the process currently running
> kill # kills the process that you specify (you need to use --name, --user, --uuid or --session to select the process you want to kill)
> restart # to restart the process
> flush # to remove the dead processes from the ps list
```


