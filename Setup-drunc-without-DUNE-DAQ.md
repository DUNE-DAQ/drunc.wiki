It's important to realise that without DUNE-DAQ you will **not** be able to start DAQ applications nor to generate DAQ configurations. In principle, you _can_ run `drunc` on a host that does not have DUNE-DAQ and start DAQ applications on hosts that do have DUNE-DAQ. For now, as long as the only thing you want to do is run with controllers (which are Python binaries in drunc) you are fine to follow the instructions below. You will need `docker` ([installation instructions](https://docs.docker.com/engine/install/#server)) to start `kafka` and `pocket`([installation and setup instructions](https://github.com/DUNE-DAQ/pocket)). Standalone running instructions are [here](https://github.com/DUNE-DAQ/drunc/wiki/Running-drunc-with-pocket-kafka#to-achieve-the-following-with-a-containerized-kafka).

You first need a Python venv:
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

You can now follow the instructions about setting up your own Kafka instance [here](https://github.com/DUNE-DAQ/drunc/wiki/Running-drunc-with-pocket-kafka).

After that head to the [running instructions](https://github.com/DUNE-DAQ/drunc/wiki/Running-drunc).
