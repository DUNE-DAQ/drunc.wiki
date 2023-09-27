# Command structure
Any command sent to `drunc` has the same basic structure:
```
message Request {
  Token token = 1;
  optional google.protobuf.Any data = 2;
}

message Response {
  Token token = 1;
  optional google.protobuf.Any data = 2;
}
```

## `Token`s
Have the following form:
```
message Token {
  string token = 1;
  string user_name = 2;
}
```

Right now, this token can be anything, simply because the authorisation/authentication facilities are not integrated into `drunc`. In the future, this is likely going to be an SSO token from CERN or FNAL (or nothing, if you are not running at these places or do not want to have authorisation/authentication).

# Command structure

The command structure is described [here](https://github.com/DUNE-DAQ/druncschema/blob/863b0bb3a3a80f89f2deedbb90d96436e7efa8bc/schema/druncschema/request_response.proto#L8). The payload is a `google.protobuf.Any`, and it's not a required field.

Every time you send a command, `drunc` tries to execute it, and returns data and the sender's token (maybe we don't need the sender's token?). The format of the answers is [here](https://github.com/DUNE-DAQ/druncschema/blob/863b0bb3a3a80f89f2deedbb90d96436e7efa8bc/schema/druncschema/request_response.proto#L13). It can happen that no data is returned. If the command fails, the RPC is interrupted, and no data is returned. Sometimes, you may be able to format the error into human-readable text or stack by following the logic in [here](https://github.com/DUNE-DAQ/drunc/blob/55f0498f7732265ee808799a405962155f8ca2bc/src/drunc/controller/utils.py#L48-L58). The `Stacktrace` and `PlainText` message are defined [here](https://github.com/DUNE-DAQ/druncschema/blob/863b0bb3a3a80f89f2deedbb90d96436e7efa8bc/schema/druncschema/generic.proto).

# Self-description

Drunc controllers and the process manager have the ability to self-describe themselves. A `describe` RPC call can be made to the endpoint, and it should respond with a message of the format [Description](https://github.com/DUNE-DAQ/druncschema/blob/863b0bb3a3a80f89f2deedbb90d96436e7efa8bc/schema/druncschema/request_response.proto#L27). This message contains a list of [Commands](https://github.com/DUNE-DAQ/druncschema/blob/863b0bb3a3a80f89f2deedbb90d96436e7efa8bc/schema/druncschema/request_response.proto#L19) which can be sent to the endpoint.

# Controller

## Describing the controller's FSM
The Controller's FSM is a bit of a weird one, you can ask the controller to `describe_fsm`. The controller will answer with data of the format [FSMCommandsDescription](https://github.com/DUNE-DAQ/druncschema/blob/863b0bb3a3a80f89f2deedbb90d96436e7efa8bc/schema/druncschema/controller.proto#L74). This message will contain a list of [FSMCommandDescription](https://github.com/DUNE-DAQ/druncschema/blob/863b0bb3a3a80f89f2deedbb90d96436e7efa8bc/schema/druncschema/controller.proto#L65). These commands can contain a list of [Arguments](https://github.com/DUNE-DAQ/druncschema/blob/863b0bb3a3a80f89f2deedbb90d96436e7efa8bc/schema/druncschema/controller.proto#L46) that need to be specified for some transitions.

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