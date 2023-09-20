# Authorisation/Authentication
Any command to drunc sent over `gRPC` has the format described [here](https://github.com/DUNE-DAQ/druncschema/blob/863b0bb3a3a80f89f2deedbb90d96436e7efa8bc/schema/druncschema/request_response.proto#L8). This means that you will need to have a token and a user name for each command.

Right now, this token can be anything, simply because the authorisation/authentication facilities are not integrated into `drunc`. In the future, this is likely going to be an SSO token from CERN or FNAL (or nothing, if you are not running at these places or do not want to have authorisation/authentication).

# Command structure

The command structure is described [here](https://github.com/DUNE-DAQ/druncschema/blob/863b0bb3a3a80f89f2deedbb90d96436e7efa8bc/schema/druncschema/request_response.proto#L8). The payload is a `google.protobuf.Any`, and it's not a required field.

Every time you send a command, `drunc` tries to execute it, and returns data and the sender's token (maybe we don't need the sender's token?). The format of the answers is [here](https://github.com/DUNE-DAQ/druncschema/blob/863b0bb3a3a80f89f2deedbb90d96436e7efa8bc/schema/druncschema/request_response.proto#L13). It can happen that no data is returned. If the command fails, the RPC is interrupted, and no data is returned. Sometimes, you may be able to format the error into human-readable text or stack by following the logic in [here](https://github.com/DUNE-DAQ/drunc/blob/55f0498f7732265ee808799a405962155f8ca2bc/src/drunc/controller/utils.py#L48-L58). The `Stacktrace` and `PlainText` message are defined [here](https://github.com/DUNE-DAQ/druncschema/blob/863b0bb3a3a80f89f2deedbb90d96436e7efa8bc/schema/druncschema/generic.proto).

# Self-description

Drunc controllers and the process manager have the ability to self-describe themselves. An `describe` RPC call can be made to the endpoint, and it should respond with a message of the format [Description](https://github.com/DUNE-DAQ/druncschema/blob/863b0bb3a3a80f89f2deedbb90d96436e7efa8bc/schema/druncschema/request_response.proto#L27). This message contains a list of [Commands](https://github.com/DUNE-DAQ/druncschema/blob/863b0bb3a3a80f89f2deedbb90d96436e7efa8bc/schema/druncschema/request_response.proto#L19) which can be sent to the endpoint.

## Describing the controller's FSM
The Controller's FSM is a bit of a weird one, you can ask the controller to `describe_fsm`.