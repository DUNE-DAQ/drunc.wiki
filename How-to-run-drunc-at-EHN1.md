# Setting up DUNE-DAQ and drunc

Next, you need to set up `dunedaq` with a relatively new nightly (post v4.1.0), you can follow the instructions [here](https://github.com/DUNE-DAQ/daqconf/wiki) or loosely follow the following:
```bash

source /cvmfs/dunedaq.opensciencegrid.org/setup_dunedaq.sh
setup_dbt latest

dbt-create -c -n <some nightly> <some directory>

cd <some directory>/sourcecode
git clone # any DUNE-DAQ package needed

cd ..

dbt-workarea-env
dbt-build
```

Next, you will need to `cd` the directory that I denoted `<some directory>` above and install `drunc` and `druncschema`:
 
```bash
git clone git@github.com:DUNE-DAQ/druncschema
cd druncschema
pip install .

cd ..
git clone git@github.com:DUNE-DAQ/drunc
cd drunc
pip install .
```

# Running drunc

You will need at least  **3** terminal windows open, and source the `env.sh` in all three of them.


## Shell #1
This shell will be used to run the process manager, that is simply:
```bash
drunc-process-manager drunc/data/process-manager.json
<snip>
ProcessManager was started on 0.0.0.0:10054
```
This means that the process manager was started, and expects command on that host/port. If you want to change the port, you can go and edit `drunc/data/process-manager.json`, you can find it under "command_address".

## Shell #2
This shell will be the process manager CLI. It connects to the process manager from shell #1. Assuming the shell #1 was on `np04-srv-019`, this is how you would run it:
```bash
drunc-process-manager-shell np04-srv-019:10054
```
Now you can head to the [drunc-process-manager-shell documentation]() to see how to interact with it, and for example start DAQ application and controllers. 

## Shell 3
