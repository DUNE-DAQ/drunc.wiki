# gRPC

We use [Google's Remote Procedural Call](https://grpc.io/) to handle network calls between the client and server. 

# Command structure
Any command sent to a `drunc` server has the same basic structure:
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

## Command data

The payload is a `google.protobuf.Any`, and it's not a required field. This does not mean that there is no structure for the payload, in fact, the payload is dictated by schemas, but it should be packaged inside the data field of the `Request` to this format.

Similarly, the endpoint can answer (or not) with data, packaged inside an `Any` message.

# Command execution

Every time you send a command, `drunc` will check that you are allowed to execute the command, unpack the data to the appropriate format and try to execute it. If all these steps are successful you should get a response with the format above, data (optionally, if it makes sense to return any) and the sender's token (PL: although maybe we don't need the sender's token?).

You can send RPC from python, node, C++ [and many more](https://grpc.io/docs/).

## Exception handling

If any of the steps above fails, the RPC is interrupted, and no data is returned. Sometimes, you may be able to format the error into human-readable text or stack by carefully examining the exception that was thrown (on the client side). The logic in [here](https://github.com/DUNE-DAQ/drunc/blob/55f0498f7732265ee808799a405962155f8ca2bc/src/drunc/controller/utils.py#L23-L62) does this.
Right now, RPC interruption can lead to a `Stacktrace` or `PlainText` message.

The `Stacktrace` message has the format:
```
message ExceptionNotification {
  message StackLine{
    string line_text = 1;
    string line_number = 2;
    string file = 3;
  };
  string error_text = 1;
  repeated StackLine stack_trace = 2;
}
```

and the `PlainText` is simply:
```
message PlainText {
  string text = 1;
}
```

# Self-description
All the drunc servers implement a `describe` RPC. They return a `Description` object of the format:

```
message Description {
  string type = 1;
  string name = 2;
  optional string session = 3;
  repeated CommandDescription commands = 4;
  optional google.protobuf.Any broadcast = 5;
}
```
 - `type` can be `process_manager` or `controller` right now it is a string.
 - `name` is the name of the server.
 - `session` is the (optional) session name.
 - `commands` is a vector of acceptable commands to send to the endpoint.
 - `broadcast` is a description of the broadcast service.

`CommandDescription` is used to describe all the commands, it has the following format:
```
message CommandDescription {
  string name = 1;
  repeated string data_type = 2;
  string help = 3;
  string return_type = 4;
}
```
 - `name` is the name of the RPC
 - `data_type` is the format of the data that is expected inside the [`Request`](https://github.com/DUNE-DAQ/druncschema/blob/develop/schema/druncschema/request_response.proto#L8)'s data. This data is encoded in an `Any` format and decoded prior to command execution
 - `help` is a string providing help
 - `return_type` is the format of the data that should be expected inside the [`Response`](https://github.com/DUNE-DAQ/druncschema/blob/develop/schema/druncschema/request_response.proto#L13) if the command execution was successful.

For broadcasting, there is right now only one format that the `describe` command can fill, with a description of the Kafka service that is used to broadcast the log messages:
```
message KafkaBroadcastHandlerConfiguration{
  string kafka_address = 1;
  string topic = 2;
}
```
 - `kafka_address` is a bootstrap server
 - `topic` is the Kafka topic on which this service is logging.

More formats of broadcasting may be added in the future (potentially using [ERS's python binding](https://github.com/DUNE-DAQ/erskafka/tree/develop/python/erskafka)).

# Broadcasting
As mentioned earlier, the only working solution for broadcasting is Kafka. All messages feed to Kafka by drunc have the [form](https://github.com/DUNE-DAQ/druncschema/blob/develop/schema/druncschema/broadcast.proto#L51):
```
message BroadcastMessage{
  Emitter emitter = 1;
  BroadcastType type = 2;
  google.protobuf.Any data = 3;
}
```
Where:
```
message Emitter {
  string process = 1;
  string session = 2;
}
```
and
```
enum BroadcastType {
  ACK                             = 0;
  RECEIVER_REMOVED                = 1;
  RECEIVER_ADDED                  = 2;
  SERVER_READY                    = 3;
  SERVER_SHUTDOWN                 = 4;
  TEXT_MESSAGE                    = 15;
  COMMAND_EXECUTION_START         = 5;
  COMMAND_RECEIVED                = 16;
  COMMAND_EXECUTION_SUCCESS       = 6;
  EXCEPTION_RAISED                = 7;
  UNHANDLED_EXCEPTION_RAISED      = 8;
  STATUS_UPDATE                   = 9;
  SUBPROCESS_STATUS_UPDATE        = 10;
  DEBUG                           = 11;
  CHILD_COMMAND_EXECUTION_START   = 12;
  CHILD_COMMAND_EXECUTION_SUCCESS = 13;
  CHILD_COMMAND_EXECUTION_FAILED  = 14;
  FSM_STATUS_UPDATE               = 17;
}
```

Note that for now, the `data` field is only filled with [PlainText](https://github.com/DUNE-DAQ/druncschema/blob/develop/schema/druncschema/generic.proto#L7C1-L9C2) messages.

In the future, this may change.
