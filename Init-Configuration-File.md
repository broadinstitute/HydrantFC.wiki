`hydrant init` can take an optional configuration file, offering a great deal more flexibility in the initial directory and WDL structure than command-line flags and arguments alone.

Multiple `[Task <taskname>]` sections are allowed, the order of which will determine their order in the initial WDL. All fields are optional, and if developing from scratch, populating a config with empty `[Task <taskname>]` section(s) is an easy way to initialize task directories and the WDL with custom names.

Below, the available `[Task <taskname>]` section fields are listed in order of precedence from greatest to least:
```ini
[Task <taskname>]
Image=<[registry/]namespace/repo[:tag]>
Src=</path/to/src/dir/or/file>
Registry=<Docker registry>
Namespace=<Docker namespace>
Tag=<Docker tag>
```
`<taskname>` is the name of the `task` section within the WDL, as well as the task folder and Docker repo (the latter two only if the `Image` field is undefined).

**(4.0.a3)** If an `Image` field is defined, no task directory will be created for the named task, but the task will be in the WDL with the specified image in its `runtime` section. _**All other fields will be ignored.**_

If the `Src` field is defined, the indicated file or contents of the indicated directory will be copied to the `src` directory of the task.

The remaining fields will be used for the `runtime` section of the task in the WDL, as well as to initialize the `[Docker]` section of the task's `hydrant.cfg`.