[This page](https://github.com/DUNE-DAQ/drunc/wiki/Interfacing-drunc-with-a-UI) provides an entry point to the way the drunc server should be interfaced.

This document refers to the Process manager in particular.

# Endpoints
## `describe`
... is already described in [here](https://github.com/DUNE-DAQ/drunc/wiki/Interfacing-drunc-with-a-UI).

## `boot`


# Messages
##

```
  rpc describe(Request) returns (Response) {}
  rpc boot   (Request) returns (Response) {}
  rpc restart(Request) returns (Response) {}
  rpc kill   (Request) returns (Response) {}
  rpc flush   (Request) returns (Response) {}
  rpc ps     (Request) returns (Response) {}
  rpc logs   (Request) returns (stream Response) {}
```

Each RPC call is described here.

