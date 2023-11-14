[This page](https://github.com/DUNE-DAQ/drunc/wiki/Interfacing-with-drunc) provides an entry point to the way the drunc server should be interfaced.

This document refers to the Controller in particular. Its proto file can be found [here](https://github.com/DUNE-DAQ/druncschema/blob/develop/schema/druncschema/controller.proto)

# Messages
Remember that all the messages sent to and received from the controller follow the `drunc` schema described [here](https://github.com/DUNE-DAQ/drunc/wiki/Interfacing-with-drunc#command-structure). All the messages described here will end up in some form or another in the `data` fields of the `Request` and `Response` after being `Any`fied.


# Endpoints
Each RPC call is described here.

## describe
... is already described in [here](https://github.com/DUNE-DAQ/drunc/wiki/Interfacing-with-drunc).

## describe_fsm
One can ask the controller to specifically describe its FSM. The controller will answer with data of the format [FSMCommandsDescription](https://github.com/DUNE-DAQ/druncschema/blob/863b0bb3a3a80f89f2deedbb90d96436e7efa8bc/schema/druncschema/controller.proto#L74). This message will contain a list of [FSMCommandDescription](https://github.com/DUNE-DAQ/druncschema/blob/863b0bb3a3a80f89f2deedbb90d96436e7efa8bc/schema/druncschema/controller.proto#L65). These commands can contain a list of [Arguments](https://github.com/DUNE-DAQ/druncschema/blob/863b0bb3a3a80f89f2deedbb90d96436e7efa8bc/schema/druncschema/controller.proto#L46) that need to be specified for some transitions.

## FSM commands
FSM commands can be sent to the controller by using the RPC endpoint `execute_fsm_command`, by setting the `data` in the request to be and [FSMCommand](https://github.com/DUNE-DAQ/druncschema/blob/863b0bb3a3a80f89f2deedbb90d96436e7efa8bc/schema/druncschema/controller.proto#L24). The command specifies:
```
message FSMCommand{
  string command_name = 1;
  map<string, google.protobuf.Any> arguments = 2;
  repeated string children_nodes = 3;
  optional string data = 4;
}
```
 - `command_name` (1) is the usual `conf`, `start`, `drain_dataflow` etc.
 - `arguments` (2) are a map of argument names to values. These are defined by the FSM interfaces, and the list is accessible by doing `describe_fsm`.
 - `children_nodes` (3) is a list of children on which to execute the FSM command. If nothing is specified, the controller the command on all the children.
 - `data` (4) is a JSON string that is produced by the controller's FSM interfaces, and used to communicate between controllers. The user should not fill this out manually.

## Status call

The `get_status` or `get_children_status` call can be issued at any point, the controller will return a [Status](https://github.com/DUNE-DAQ/druncschema/blob/863b0bb3a3a80f89f2deedbb90d96436e7efa8bc/schema/druncschema/controller.proto#L83) message or a list of statuses for each of the children. There is no way to get status deeper than one of a direct child.

## Include/Exclude

Excluded nodes won't be passed FSM commands. This command will apply to the controller and all its descendants.

```
service Controller {
  rpc ls                         (Request) returns (Response) {}
  rpc describe                   (Request) returns (Response) {}
  rpc get_children_status        (Request) returns (Response) {}
  rpc get_status                 (Request) returns (Response) {}

  rpc describe_fsm               (Request) returns (Response) {}
  rpc execute_fsm_command        (Request) returns (Response) {}
  rpc include                    (Request) returns (Response) {}
  rpc exclude                    (Request) returns (Response) {}

  rpc take_control               (Request) returns (Response) {}
  rpc surrender_control          (Request) returns (Response) {}
  rpc who_is_in_charge           (Request) returns (Response) {}
}
```