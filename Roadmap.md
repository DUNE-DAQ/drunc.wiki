# Generic development

## Configuration
The sharing of configuration data really needs to be figured out. Some very ugly hacks were made to include controllers into daqconf (drunc process manager generates the controller configuration on the fly). We need to further integrate controller configuration into OKS.

## Authorisation/Authentication
drunc mocks the authorisation system by requiring a token for each command. The reason this is not more fletched out is because we have not yet figured out how to do this with CERN/FNAL SSO.

## Kubernetes process manager
This is a sufficiently large task to be here. Once this is done drunc can finally become drunk (DUNE RUN Kontrol).

## Session manager
Needs to be designed and created.

## UIs
Right now we have some very simplistic CLIs that require the user to have 3 terminal windows open. We need to figure out how the WebUI will connect to the drunc endpoints and their interactions.

# Controller development

## FSM sequence commands
It is not possible to send sequence commands right now. I think the only way to do this is in the server-side controller because the parent controller should be able to send a command resulting in many smaller FSM commands being executed. Unfortunately, this is a relatively complicated thing to do.

## FSM interfaces
Needs to be extended to include (these are low-hanging fruits):
 - [ ] run number service from database
 - [ ] run configuration saver to database
 - [ ] ELisA logbook
 - [ ] DocDB logbook
 - [ ] pin threading

## Include/Exclude to take a child parameter
The controller should be able to exclude not only self but one or more of its children.

# Process manager
## User management
It's unclear whether this is possible with SSH, but it would be nice to be able to start processes as different users.

## Services
Again it is unclear what is the relation between drunc and generic DAQ services. I suspect we would need a _drunc_ way to start services and grab their logs, whether and how this needs to interact with `daq-kube/pocket` is still to be figured out.
