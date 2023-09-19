# Starting Kafka

Make sure you have docker installed on the machine

Then, you will need to set up Kafka. One way to do it is to use pocket:
```bash
unset KUBECONFIG # just in case you have some other Kubernetes running on that machine
git clone git@github.com:DUNE-DAQ/pocket.git
cd pocket
SERVICES=opmon make setup.local
eval $(make env)
```

You should confirm that Kafka is up before starting `drunc`. You can do that with:
```bash
kubectl get pod -n kafka-kraft -w
```

And waiting that the `kafka-0` pod gets its `Running` status (`ctrl-c` when that is the case).

# Creating a python venv

```bash
python -m venv venv
source venv/bin/activate
```

# Starting drunc

Then, you need to check out `drunc` and `druncschema`:
```bash
git clone git@github.com:DUNE-DAQ/druncschema -b feature/controller
cd druncschema
pip install -e .
cd ..
git clone git@github.com:DUNE-DAQ/drunc -b feature/controller
cd drunc
pip install -e .
cd ..
```

# Running drunc process manager

In terminal 1:
```bash
drunc-process-manager drunc/data/process-manager.json
```

And, in terminal 2:
```bash
drunc-process-manager-shell localhost:10054
> boot --conf-type drunc drunc/data/controller-boot-one.json
# This last command should start 1 controller and 2 DAQ applications
# From there, you can:
> ps # shows the process currently running
> kill # kills the process that you specify (you need to use --name, --user, --uuid or --session to select the process you want to kill)
> restart # to restart the process
> flush # to remove the dead processes from the ps list
```

Now you have started 2 controllers

# Controlling the topcontroller

You will need yet another shell to do
```bash
drunc-controller-shell localhost:3600
> ls
> man --command fsm
> man
> fsm conf some_int 123 some_str abc
...
```

# Stopping Kafka

Note that when you are done, you can stop Kafka from the shell where you ran pocket by doing:

```bash
make destroy.local
```

Alternatively, you can head to your Docker client and stop the pocketdune container.

