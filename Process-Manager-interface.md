[This page](https://github.com/DUNE-DAQ/drunc/wiki/Interfacing-drunc-with-a-UI) provides an entry point to the way the drunc server should be interfaced.

This document refers to the Process manager in particular. Its proto file can be found [here](https://github.com/DUNE-DAQ/druncschema/blob/develop/schema/druncschema/process_manager.proto)

# Messages
Remember that all the messages sent to and received from the process manager follow the `drunc` schema described [here](https://github.com/DUNE-DAQ/drunc/wiki/Interfacing-with-drunc#command-structure). All the messages described here will end up in some form or another in the `data` fields of the `Request` and `Response` after being `Any`fied.

## ProcessRestriction
This message represents a set of hosts one which a process is allowed to run. This has not been particularly well thought off, but the assumption here is that there will either be a list of acceptable hosts or a list of groups of hosts on which the process can be run.

```
message ProcessRestriction {
  repeated string allowed_hosts = 1;
  repeated string allowed_host_types = 2;
}
```

## CommandNotificationMessage
This is not used and should be deleted.

```
message CommandNotificationMessage {
  string user = 1;
  string command = 2;
}
```

## GenericNotificationMessage
This is not used and should be deleted.

```
message GenericNotificationMessage {
  string message = 1;
}
```

## ExceptionNotification
This is not used. The idea was to detect process exceptions, serialise them and pass them back to the client. I am not even sure this is possible so this can ignored for now.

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

## LogRequest
This message is used to request logs from processes. It uses a `query` ([ProcessQuery]()) to figure out which process to get the logs from. The `how_far` integer is the number of lines the user wants back. 

```
message LogRequest {
  ProcessQuery query = 1;
  int32 how_far = 2;
}
```

## LogLine
This is a line from the logs. `uuid` is the process unique identifier ([ProcessUUID]()), and `line` is the text of the log.

```
message LogLine {
  ProcessUUID uuid = 1;
  string line = 2;
}
```

## ProcessUUID
This is a process unique identifier, encoded in a string.

```
message ProcessUUID {
  string uuid = 1;
}
```

## ProcessMetadata

```
message ProcessMetadata {
  ProcessUUID uuid = 1;
  string user = 2;
  optional string session = 3;
  string name = 4;
}
```

message ProcessQuery {
  repeated ProcessUUID uuids = 1;
  repeated string names = 2;
  string user = 3;
  string session = 4;
}

message ProcessDescription {
  message StringList {
    repeated string values = 1;
  };
  message ExecAndArgs{
    string exec = 1;
    repeated string args = 2;
  };
  ProcessMetadata metadata = 1;
  map<string,string> env = 2;
  repeated ExecAndArgs executable_and_arguments = 3;
  string process_execution_directory = 4;
  string process_logs_path = 5;
  // map<string,string> runtime_environment = 4;
}

message ProcessInstance {
  ProcessDescription process_description = 1;
  ProcessRestriction process_restriction = 2;
  enum StatusCode {
    RUNNING = 0;
    DEAD = 1;
  };
  StatusCode status_code = 3;
  int32 return_code = 4;
  ProcessUUID uuid = 5;
}

  message BootRequest {
    ProcessDescription process_description = 1;
    ProcessRestriction process_restriction = 2;
  }

  message ProcessInstanceList{
    repeated ProcessInstance values = 1;
  }

# Endpoints
## `describe`
... is already described in [here](https://github.com/DUNE-DAQ/drunc/wiki/Interfacing-drunc-with-a-UI).

## `boot`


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

