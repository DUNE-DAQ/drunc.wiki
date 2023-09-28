It's important to realise that without CVMFS you will **not** be able to start DAQ applications. As long as the only thing you want to do is run with controllers (which are python binaries in drunc) you are fine to follow the instructions below. You will need `docker` to start Kafka and pocket.

# Create a python venv

```bash
python -m venv venv
source venv/bin/activate
```

# Setting up drunc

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

You can now follow the instructions about setting up Kafka and running [here](https://github.com/DUNE-DAQ/drunc/wiki/How-to-run-drunc-when-Kafka-is-not-provided).



