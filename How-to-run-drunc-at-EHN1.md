# Setting up DUNE-DAQ and drunc

Next, you need to set up `dunedaq` with a relatively new nightly (post v4.1.0), you can follow the instructions [here](https://github.com/DUNE-DAQ/daqconf/wiki):
```bash

source /cvmfs/dunedaq.opensciencegrid.org/setup_dunedaq.sh
setup_dbt latest

dbt-create -c -n <some nightly> <some directory>

cd <some directory>/sourcecode
git clone # any DUNE-DAQ package needed

cd ..

dbt-workarea-env
dbt-build

git clone git@github.com:DUNE-DAQ/druncschema
cd druncschema
pip install .

cd ..
git clone git@github.com:DUNE-DAQ/drunc
cd drunc
pip install .
```

# Running drunc

You will need at least  **three** terminal windows open, and source the `env.sh` in all three of them.


## Terminal 1
```bash
drunc-process-manager drunc/data/process-manager.json
```

# Terminal 2
```bash
drunc-process-manager-shell drunc/data/process-manager.json
> boot --conf-type drunc drunc/data/controller-boot-one.json my-session
# This last command should start 1 controller and 2 DAQ applications
# From there, you can:
> ps # shows the process currently running
> kill # kills the process that you specify (you need to use --name, --user, --uuid or --session to select the process you want to kill)
> restart # to restart the process
> flush # to remove the dead processes from the ps list
```

# Terminal 3
