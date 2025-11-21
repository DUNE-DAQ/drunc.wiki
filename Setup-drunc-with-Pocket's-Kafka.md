# Why?

If you want to work on a machine that is not managed by a HEP department, or at a lab, you will need to have 
 - Access to [CVMFS](https://cvmfs.readthedocs.io/en/stable/) - this is CERN's software distribution service. You will also need access to the `dunedaq-development.opensciencegrid.org` area.
 - Installations of 
    - [`docker`](https://docs.docker.com/engine/install/#server).
    - [`pocket`](https://github.com/DUNE-DAQ/pocket).

# Setting up Kafka with pocket
Here are the steps you need to follow:

 0. Make sure docker works: `docker run hello-world`. It should say "Hello from Docker!" somewhere the lines printed.
 1. Clone pocket: `git clone https://github.com/DUNE-DAQ/pocket`
 2. Grab this particular commit:
```bash
cd pocket
git checkout 406b66a49b270a09305183e999418711ce1cf6cd
```
and ignore the detached head state warning.

 3. Start the monitoring facilities:
```bash
cd pocket
SERVICES=OPMON make setup.local # actually, this will also setup Opmon/Grafana, which could be useful for different reasons.
```
 4. Add the kubernetes facilities to your shell: `eval $(make env)`
 5. Wait for `Kafka` to start
```bash
kubectl get pods -n kafka-kraft -w
NAME      READY   STATUS    RESTARTS   AGE
kafka-0   1/1     Running   0          28d
```
Make sure that the status is "Running" before starting `drunc`. You can `ctrl-c` the `kubectl` command when that is the case.

# Modify configurations to point to your Kafka
For the process manager, start it with
```bash
drunc-process-manager ssh-pocket-kafka
```

For the unified shell:
```bash
drunc-unified-shell ssh-pocket-kafka oks-conf.data.xml session-name
```

For the DAQ session, it's a bit more involved, you need to go inside oks configuration XML and all the included XML, and modify the broadcaster services to point to `localhost:31014`. Then recompile and run drunc.

# Stopping Kafka
Go back to your pocket directory and do
```bash
make destroy.local
```