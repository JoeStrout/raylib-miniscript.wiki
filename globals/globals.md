## Global Intrinsics

|Name | Parameters | Purpose |
|-----|------------|---------|
|[import](global.import) |**libname**="" |Import a MiniScript library by name, searching MS_IMPORT_PATH; stores the module under that name and returns it |
|[exit](global.exit) |**resultCode** |Exit the program with the given result code |
|[env](global.env) | |Get a map of all environment variables |
|[shellArgs](global.shellArgs) | |Get the script path and the command-line arguments following it |
|[run](global.run) |**path**="" |Load and run a MiniScript file in the current interpreter context |
|[autoUnload](global.autoUnload) |**resource** |Flag a raylib resource to be unloaded automatically when no longer referenced; returns the resource |
|[resourceCounts](global.resourceCounts) | |Get a map of currently loaded resource counts by type (Image, Texture, Font, etc.) |
|[hostMemory](global.hostMemory) | |see HostBytesInUse above. |

