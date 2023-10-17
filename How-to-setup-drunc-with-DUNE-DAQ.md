# Setting up a software area
You need to set up `dunedaq` with a relatively new nightly (post v4.1.0), you can use the instructions [here](https://github.com/DUNE-DAQ/daqconf/wiki) or loosely follow these:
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

# **Optionally** installing `drunc` from its sources
A couple of reasons for doing this:
- You want the latest and greatest `drunc`,
- Your nightly is older than `NAFD23-10-16`,
- You want to modify `drunc`.

You will need to `cd` the directory that is denoted `<some directory>` above and install `drunc` and `druncschema`:
 
```bash
git clone git@github.com:DUNE-DAQ/druncschema
cd druncschema
pip install .
cd ..

git clone git@github.com:DUNE-DAQ/drunc
cd drunc
pip install .
cd ..
```

# **Optionally** starting a Kafka instance
Reasons for doing this:
- You are not at EHN1.

You need to set up a Kafka instance and do modifications to the configurations, see how to do that [here](https://github.com/DUNE-DAQ/drunc/wiki/How-to-setup-drunc-when-Kafka-is-not-provided).

# What next?
Now head to [the running instructions](https://github.com/DUNE-DAQ/drunc/wiki/Running-drunc) to start `drunc`.