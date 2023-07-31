# Starting Kafka

Let's start with `Kafka` in `pocket`:
```bash
# setup the web proxy if you are at NP04
source ~np04daq/bin/web_proxy.sh

git clone git@github.com:DUNE-DAQ/pocket.git

cd pocket

#start up opmon, which starts Kafka
SERVICES=opmon make setup.local

eval $(make env)

cd ../

# unsetup the web proxy if you are at NP04
source ~np04daq/bin/web_proxy.sh -u
```

You should confirm that Kafka is up before starting `drunc`. You can do that with:

```bash
kubectl get pod -n kafka-kraft -w
```
And waiting that the `kafka-0` pod gets its `Running` status (`ctrl-c` when that is the case).

# Seting up DUNE-DAQ and drunc

Next, you need to set up `dunedaq` with a relatively new nightly (post v4.1.0):
```bash

source /cvmfs/dunedaq.opensciencegrid.org/setup_dunedaq.sh
setup_dbt latest

# /!\ Note the -s in the next command:
dbt-create -c -s -n <some nightly> <some directory>

cd <some directory>
dbt-workarea-env

# 2 packages needed
cd sourcecode

git clone git@github.com:DUNE-DAQ/druncschema -b plasorak/separate-grpc-proto
cd druncschema


# We use Python to generate the gRPC protos, hence the command after
# (setup the web proxy first if you are at NP04)
pip install -r requirements.txt
cd ..
# Now we use pyGRPC to build
git clone git@github.com:DUNE-DAQ/daq-cmake -b plasorak/grpc-codegen

# rest is just DUNE-DAQ bread and butter
cd ../
dbt-workarea-env
dbt-build
```

Then (not from inside the `sourcecode` directory):
```bash
git clone git@github.com:DUNE-DAQ/drunc.git
cd drunc
# (setup the web proxy first if you are at NP04)
pip install -e .
cd ..
# (un-setup the web proxy if you are at NP04)
```

# Running drunc process manager

You will then need to open another terminal and source `env.sh` in your working directory (this will setup `drunc` in that terminal too).

Finally, in terminal 1:
```bash
drunc-process-manager drunc/data/process-manager.json
```

And, in terminal 2:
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

# Stopping Kafka

Note that when you are done, you can stop Kafka from the shell where you ran pocket by doing:

```bash
make destroy.local
```

