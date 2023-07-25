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

You should see that the pocket control plane is running in Docker.

After a couple of minutes, you should have access to the [K8s dashboard](http://localhost:31001/#/pod?namespace=kafka-kraft), where you will be able to check that Kafka has started.

Make sure the kafka pod is in "running" state before starting drunc.

# Creating a python venv

```bash
python -m venv venv
source venv/bin/activate
```

# Starting drunc

Then, you need to check out `drunc` and `druncschema`:
```bash
git clone git@github.com:DUNE-DAQ/druncschema
cd druncschema
git checkout **2a361b1c045a9229025d51aaff3cd8efeff192cc**
pip install -r requirements.txt
./generate_protos
pip install -e .
cd ..
git clone git@github.com:DUNE-DAQ/drunc.git -b plasorak/kafka-broadcast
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
drunc-process-manager-shell drunc/data/process-manager.json
> boot --conf-type drunc drunc/data/controller-boot-one.json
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

Alternatively, you can head to your Docker client and stop the pocketdune container.

