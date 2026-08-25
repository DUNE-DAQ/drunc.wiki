# To run the `k8s` process manager in ehn1.
**Note** - while in the development period, if testing on the np04 machines, you must use the one that is part of the k8s cluster, ie `np04-srv-016` or `np04-srv-019`.

## 1. SSH into np04-srv-016 and set the k8s configuration:
Set KUBECONFIG to the configuration file corresponding to the server you are using. The configuration suffix must match the server number.

For example, on np04-srv-016:

`export KUBECONFIG=/nfs/home/np04daq/.kube/config.016`

On np04-srv-019:

`export KUBECONFIG=/nfs/home/np04daq/.kube/config.019`

This needs to be set each time you open a new shell.

## 2. Clone `drunc` 
```bash
git clone git@github.com:DUNE-DAQ/drunc.git -b develop
cd drunc
pip install -e .[dev]
```

## You can then boot a session with `drunc-unified-shell`

## 3. Launch the `k8s` process manager and boot a session with `drunc-unified-shell`
```bash
drunc-unified-shell k8s config/daqsystemtest/example-configs.data.xml [configuration_session_id] [session_name]
```
From here you can use all the commands as usual.

# For run control experts:
You can also run 3 terminals, one for the `drunc-process-manager`, another for the `drunc-process-manager-shell` and one more for the `drunc-controller-shell`.

## 3. Launch the `k8s` process manager on a chosen port (e.g., `5001`)
```bash
drunc-process-manager k8s 5001
[2025/07/29 15:23:43] INFO process_manager.py:90 process_manager: process_manager communicating through
address 10.73.136.36:5001
```

## 4.In a new shell, after sourcing the DAQ environment again, connect to the process manager:
```bash
drunc-process-manager-shell grpc://10.73.136.36:5001
```

where you will be able to send process manager commands like: `boot`, `ps`, `kill`, etc..

# Running a session
Note: session name must match the RFC1123 format: lowercase alphanumeric or '-', start/end with alphanumeric, max 63 chars.

## 1. Boot the applications
```bash
boot oksconflibs:config/daqsystemtest/example-configs.data.xml [configuration_session_id] [session_name]
```

## 2. In a third shell, connect to the controller:
```bash
drunc-controller-shell grpc://10.244.11.222:45105
```
Now you can send FSM commands as usual.

## 3. To delete all the pods, from process manager shell
```bash
kill —session [session_name]
or
terminate
```



# Run commands for a pod

## run commands from an interactive shell
```bash
kubectl -n [namespace/session name] exec -it [podname/application] -- bash
```
now you are able to run the commands like `lscpu` , `htop`and `taskset` as usual.


## run commands directly
```bash
kubectl -n [namespace/session name] exec [podname/application]] -- <command> [args...]
```


# Troubleshooting
## Hugepages Cleanup for Switching Between SSH PM and K8s/
The problem mainly appears when switching between the two PMs, where resources associated with a previously terminated session may still be occupied and interfere with the next session.

Until the resource lifecycle and cleanup responsibility are fully understood, the following procedure provides a safe way to recover these resources without blindly deleting or releasing resources that may still be in use.

When booting a K8s session, after verifying that the configuration requests the correct amount of resources for the server, the following error:
```
EAL: Error - exiting with code: 1
  Cause: ERROR: Cannot create rte_mempool!

```
may indicate that there are not enough hugepages available on the required NUMA node.

Check the available hugepages on that server:
```
 node in 0 1; do     d=/sys/devices/system/node/node${node}/hugepages/hugepages-2048kB;     pages=$(cat "$d/free_hugepages");     awk -v n="$node" -v p="$pages"         'BEGIN {printf "NUMA%d: %d pages = %.3f GiB free\n",n,p,p*2/1024}'; done
```
If the expected hugepages are not available, first verify that no active readout process is still using them.

After consulting a readout expert and confirming that the remaining hugepage files belong to a terminated session and are safe to remove, delete the stale files:
```
sudo find /dev/hugepages \
    -maxdepth 1 \
    -type f \
    -name '0000:3d:00.0map_*' \
    -delete

```
Afterwards, check the available hugepages again to confirm that the resources have been released.

