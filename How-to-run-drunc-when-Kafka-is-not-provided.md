The idea here is that you will need to start Kafka yourself and modify the `drunc`'s configuration to point to your instance.

This is relatively easy with [pocket](https://github.com/DUNE-DAQ/pocket), but you will need to have `docker` on your machine, and `CVMFS`. If you don't have `CVMFS` accessible, then you can try to follow [these instructions](https://github.com/DUNE-DAQ/drunc/wiki/How-to-run-drunc-without-CVMFS) first.

# Setting up Kafka with pocket
Here are the steps you need to follow:

 0. Make sure docker works: `docker run hello-world`. It should say "Hello from Docker!"
 1. Clone pocket: `git clone https://github.com/DUNE-DAQ/pocket`
 2. Start the monitoring facilities:
```bash
cd pocket
SERVICES=opmon make setup.local # actually, this will also setup Opmon/Grafana, which could be useful for different reasons.
```
 3. Add the kubernetes facilities to your shell: `eval $(make env)`
 4. Wait for `Kafka` to start
```bash
kubectl get pods -n kafka-kraft -w
NAME      READY   STATUS    RESTARTS   AGE
kafka-0   1/1     Running   0          28d
```
Make sure that the status is "Running" before starting `drunc`. You can `ctrl-c` this command when that is the case.

# Modify drunc configuration to point to your Kafka
You can now follow [these instructions](https://github.com/DUNE-DAQ/drunc/wiki/How-to-setup-drunc-at-EHN1). You will need to change a bit the configuration (or even code!) after you have cloned `drunc` according to the instructions below.

For the process manager, it's very simple: in the file [drunc/data/process_manager_pocket.json](https://github.com/DUNE-DAQ/drunc/blob/develop/data/process-manager-pocket.json), make sure that the `kafka_address` is pointing to the correct place.

If you are just running controllers off of `drunc/data` (for example, you have booted them with [`controller-boot-many.json`](https://github.com/DUNE-DAQ/drunc/blob/develop/data/controller-boot-many.json)), it's also quite simple: the files [topcontroller](https://github.com/DUNE-DAQ/drunc/blob/develop/data/topcontroller-conf.json), [controller0](https://github.com/DUNE-DAQ/drunc/blob/develop/data/controller0-conf.json) also contain a `kafka_address` entry, which you can modify.

If you intend to start DAQ applications with `pm > boot daqconf`, you actually need to modify the code (I know... that's bad, but that may change soon): head to [`drunc/src/drunc/process_manager/process_manager_driver.py`](https://github.com/DUNE-DAQ/drunc/blob/develop/src/drunc/process_manager/process_manager_driver.py) and modify the line 69 to point towards the Kafka you need. You will then need to `pip install .` again.

# Stopping Kafka
Go back to your pocket directory and do
```bash
make destroy.local
```