[This page](https://github.com/DUNE-DAQ/drunc/wiki/Messaging-format) provides an entry point to the way the drunc server should be interfaced.

This document refers to the `controller` in particular. Its `proto` can be found [here](https://github.com/DUNE-DAQ/druncschema/blob/develop/schema/druncschema/controller.proto)

# `drunc-controller-shell`
This is the interface through which the user interacts with the `root_controller`. This output is the same for the `controller-shell` as it is for the `unified-shell`. Each available `controller-shell` command will be described here. 

## `connect`
Currently broken, return to me.

## `exclude` (`include`)
`exclude`s (`include`s) the current `controller` and all of its children from executing `fsm` commands.

## `fsm`
Denotion for executing FSM commands. The structure is
```bash
fsm <command> <arguments>
```
More details on the available FSM commands is provided [here](https://github.com/DUNE-DAQ/drunc/wiki/FSM).

## `quit`
In `drunc-unified-shell`, this closes the managed applications and the `unified-shell`, returning back to the bash shell. In `drunc-controller-shell`, this closes the connection to the `controller`.

## `surrender-control` (`take-control`)
Surrenders (takes) control of the applications and controllers managed by the current controller. If these are executed from the `root-controller` (default controller from which commands are sent with `drunc-unified-shell`), this applies to all applications. If these are executed from one of the subcontrollers, it will apply to that segment only.

## `take-control`
Takes control of the applications and controllers managed by the current controller. Analogous to `surrender-control`. 

## `who-is-in-charge`
Prints the person who is in charge of the current run. This is known as the actor.

## `describe`
Describes the controller endpoint commands, which define all the `gRPC` calls. The printed command descriptions are not designed to be available to the user through the shell, they are for internal use. [Sample output](https://github.com/DUNE-DAQ/drunc/wiki/Sample-outputs#describe).

## `exit`
Works the same way as `quit`.

## `help`
Gives you help with commands that have been documented. This can be used as just `help` to declare all the commands that are available at any given time, or as `help <command>` describes what `<command>` does and its arguments. [Sample output](https://github.com/DUNE-DAQ/drunc/wiki/Sample-outputs#help---from-drunc-unified-shell).

## `ls`
List all the processes under the control of the current controller. For `drunc-unified-shell` this lists the segment controllers, and for `drunc-controller-shell` this includes all the applications. [Sample output](https://github.com/DUNE-DAQ/drunc/wiki/Sample-outputs#ls---from-drunc-unified-shell).

## `status`
Defines the status of the directly controlled applications. [Sample output](https://github.com/DUNE-DAQ/drunc/wiki/Sample-outputs#status---from-drunc-unified-shell).

## `whoami`
Prints who the current actor is.


# Endpoints
Each `gRPC` call is described here. Note that these are commands that the `controller` endpoint uses, and are not available in `drunc-controller-shell`. 

## `describe`
Describes the available endpoint commands.

## `describe_fsm`
One can ask the controller to specifically describe its FSM. The controller will answer with data of the format [FSMCommandsDescription](https://github.com/DUNE-DAQ/drunc/wiki/Controller-interface#fsmcommandsdescription). This message will contain a list of [FSMCommandDescription](https://github.com/DUNE-DAQ/drunc/wiki/Controller-interface#fsmcommanddescription). These commands can contain a list of [Arguments](https://github.com/DUNE-DAQ/drunc/wiki/Controller-interface#arguments) that need to be specified for some transitions.

## `execute_fsm_command`
FSM commands can be sent to the controller by using the RPC endpoint `execute_fsm_command`:
 - input: [FSMCommand](https://github.com/DUNE-DAQ/drunc/wiki/Controller-interface#fsmcommand)
 - output: [FSMCommandResponse](https://github.com/DUNE-DAQ/drunc/wiki/Controller-interface#fsmcommandresponse)
 - interruption/exceptions:
    - The sender is not in control of the controller
    - The arguments in the input data are not of correct type
    - The mandatory arguments were not specified

## `get_status`
 - input: None
 - output: [Status message](https://github.com/DUNE-DAQ/drunc/wiki/Controller-interface#status)
 - interruption/exceptions:
    - None hopefully

## `get_children_status`
 - input: None
 - output: [ChildrenStatus message](https://github.com/DUNE-DAQ/drunc/wiki/Controller-interface#childrenstatus)
 - interruption/exceptions:
    - One child cannot be reached (I think)

## `ls`
 - input: None
 - output: [PlainTextVector](https://github.com/DUNE-DAQ/druncschema/blob/develop/schema/druncschema/generic.proto#L11) containing all a list of the controller's children
 - interruption/exceptions:
    - None hopefully

## `exclude`
Excluded nodes won't be passed FSM commands. This command excludes the controller and all its descendants.
 - input: None (TODO should be a list of children to exclude)
 - output: [PlainText](https://github.com/DUNE-DAQ/druncschema/blob/develop/schema/druncschema/generic.proto#L7) of the form: "<controller_name> excluded"
 - interruption/exceptions:
    - The sender is not in control of the controller
    - The controller is already excluded

## `include`
Excluded nodes won't be passed FSM commands. This command includes the controller and all its descendants.
 - input: None (TODO should be a list of children to include)
 - output: [PlainText](https://github.com/DUNE-DAQ/druncschema/blob/develop/schema/druncschema/generic.proto#L7) of the form: "<controller_name> included"
 - interruption/exceptions:
    - The sender is not in control of the controller
    - The controller is already included

## `take_control`
Takes control of a controller and it's children
 - input: None (TODO should be a list of children to take control of)
 - output: [PlainText](https://github.com/DUNE-DAQ/druncschema/blob/develop/schema/druncschema/generic.proto#L7) of the form: "<user_name> took control"
 - interruption/exceptions:
    - Someone is already in control of the controller (including the same user name)

## `surrender_control`
Surrenders control of a controller and it's children
 - input: None (TODO should be a list of children to surrender the control of)
 - output: [PlainText](https://github.com/DUNE-DAQ/druncschema/blob/develop/schema/druncschema/generic.proto#L7) of the form: "<user_name> surrendered control"
 - interruption/exceptions:
    - The sender is not in control of the controller

## `who_is_in_charge`
Says who is controlling the controller
 - input: None
 - output: [PlainText](https://github.com/DUNE-DAQ/druncschema/blob/develop/schema/druncschema/generic.proto#L7) of the form: "<user_name>"
 - interruption/exceptions:
    - None hopefully.
