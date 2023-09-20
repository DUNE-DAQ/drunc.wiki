# Interfacing with drunc for UI work

## Authorisation/Authentication
Any command to drunc sent over `gRPC` has the format described [here](https://github.com/DUNE-DAQ/druncschema/blob/863b0bb3a3a80f89f2deedbb90d96436e7efa8bc/schema/druncschema/request_response.proto#L8). This means that you will need to have a token and a user name for each command.

Right now, this token can be anything, simply because the authorisation/authentication facilities are not integrated into `drunc`. In the future, this is likely going to be an SSO token from CERN or FNAL (or nothing, if you are not running at these places or do not want to have authorisation/authentication).

## Command structure

The 

Every time you send a command, `drunc` tries to execute it, and returns data and the sender's token (maybe we don't need the sender's token?). The format of the answers are [here](https://github.com/DUNE-DAQ/druncschema/blob/863b0bb3a3a80f89f2deedbb90d96436e7efa8bc/schema/druncschema/request_response.proto#L13). It can happen that no data is returned. If the command fails, the RPC is interrupted, and no data is returned, you generally get a message that is more or less 


Drunc controllers have the ability to self describe
