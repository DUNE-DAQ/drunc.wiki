
Python's `logging` is poorly documented, especially when it defines inheritance of the loggers
`drunc` has a pseudo-root logger defined, called `drunc`. Each subsequent child logger is referenced by the class name as `drunc.X`. The loggers have broadly been grouped as `drunc.process_manager.X`. `drunc.controller.X`, etc.

Each logger has either a `RichHandler` for viewing terminal output which will not be kept in the logs, or a `StreamHandler` for everything that gets kept in the logs. The `process_manager` has a `FileHanlder` which keeps all the output in a log file. The `controller`s have `StreamHandler` output which dumps all the logs to stream, which gets redirected by the bash output. There is also optional file handling, but this is only used for the `process_manager` as the spawned processes have their logs defined when the ouptu is redirected from `stdout` and `stderr` to the log file. 

<img width="1111" alt="image" src="https://github.com/user-attachments/assets/654112af-0c88-4bdf-87ae-d377f9e5772e" />

## Naming convention
```
<process_manager/process_manager_shell/controller/controller_shell/unified_shell/utils>.<subcategory>
```
for which `subcategory` is a parameter which can be freely named typically by the class that uses the given logger.

## Inheritance structure
The root logger is called `drunc`, and has no associated handlers.
The handlers for the relevant `logging.Logger` instances are assigned at the topmost level so they can be shared an repeated code can be minimized. 

<img width="835" alt="image" src="https://github.com/user-attachments/assets/c64e4def-a7ec-4eb7-99c5-e45c4cffffe3" />

