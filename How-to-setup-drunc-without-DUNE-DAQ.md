It's important to realise that without `CVMFS` you will **not** be able to start DAQ applications nor to generate DAQ configurations. In principle, you _can_ run `drunc` on a host that does have `CVMFS` and start DAQ applications on hosts that do have `CVMFS`. For now, as long as the only thing you want to do is run with controllers (which are python binaries in drunc) you are fine to follow the instructions below. You will need `docker` to start Kafka and pocket.

You first need a python venv:
```bash
python -m venv venv
source venv/bin/activate
```

Then, you need to check out `drunc` and `druncschema`:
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

You can now follow the instructions about setting up your own Kafka instance [here](https://github.com/DUNE-DAQ/drunc/wiki/How-to-setup-drunc-when-Kafka-is-not-provided).

After that head to the [running instructions](https://github.com/DUNE-DAQ/drunc/wiki/Running-drunc).
