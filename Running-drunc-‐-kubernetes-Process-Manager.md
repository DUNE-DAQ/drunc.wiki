# To run the `k8s` process manager
**Note** - while in the development period, if testing on the np04 machines, you must use `np04-srv-016`.

## 1. SSH into np04-srv-016 and set the k8s configuration:
```bash
export KUBECONFIG=/nfs/home/np04daq/.kube/config.016
```

## 2. Clone `drunc` and switch to the `k8s` branch
```bash
git clone git@github.com:DUNE-DAQ/drunc.git
cd drunc
git switch k8s
pip install -e .[dev]
```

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
boot oksconflibs:config/daqsystemtest/example-configs.data.xml ehn1-local-1x1-config claudia-test
```

## 2. In a third shell, connect to the controller:
```bash
drunc-controller-shell grpc://10.244.11.222:45105
```
Now you can send FSM commands as usual.

## 3. To delete all the pods, from process manager shell
```bash
kill —session claudia-test 
or
terminate
```
