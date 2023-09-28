You need to set up `dunedaq` with a relatively new nightly (post v4.1.0), you can follow the instructions [here](https://github.com/DUNE-DAQ/daqconf/wiki) or loosely follow the following:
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

Now head to [the running instructions](https://github.com/DUNE-DAQ/drunc/wiki/Running-drunc) to start `drunc`.

