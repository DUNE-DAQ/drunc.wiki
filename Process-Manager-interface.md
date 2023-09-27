[This link](https://github.com/DUNE-DAQ/drunc/wiki/Interfacing-drunc-with-a-UI) provides an entry point to the way the drunc server should be interfaced.

This document refers to the Process manager in particular.


```  rpc describe(Request) returns (Response) {}
  rpc boot   (Request) returns (Response) {}
  rpc restart(Request) returns (Response) {}
  rpc kill   (Request) returns (Response) {}
  rpc flush   (Request) returns (Response) {}
  rpc ps     (Request) returns (Response) {}
  rpc logs   (Request) returns (stream Response) {}
```

Each RPC call is described here.

# `describe`
This is a self-description function. It returns a `Description` object of the format:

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

For broadcasting, there are right now only one that the `describe` command can answer, with a description of the Kafka service that is used to broadcast the log messages:
```
message KafkaBroadcastHandlerConfiguration{
  string kafka_address = 1;
  string topic = 2;
}
```
 - `kafka_address` is a bootstrap server
 - `topic` is the Kafka topic on which this service is logging.


