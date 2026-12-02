## Global Intrinsics

|Name | Parameters | Purpose |
|-----|------------|---------|
|[import](global.import) |**libname**="" |Import a MiniScript library by name, searching MS_IMPORT_PATH; stores the module under that name and returns it |
|[exit](global.exit) |**resultCode** |Exit the program with the given result code (default 0) |
|[restart](global.restart) | |Start the program over: tear down everything it made and run the boot script again from the top, keeping only the window (its size and position) and the audio device |
|[env](global.env) | |Get a map of all environment variables |
|[shellArgs](global.shellArgs) | |Get a list of the script path and the command-line arguments following it |
|[run](global.run) |**path**="" |Load and run a MiniScript file, replacing the current program but keeping its globals |
|[autoUnload](global.autoUnload) |**resource** |Flag a raylib resource to be unloaded automatically when no longer referenced; returns the resource |
|[resourceCounts](global.resourceCounts) | |Get a map of currently loaded resource counts by type (Image, Texture, Font, etc.), plus a total |
|[hostMemory](global.hostMemory) | |Bytes of memory currently allocated by the host program (including raylib, outside the MiniScript GC), or null if this platform cannot report it.  Meaningful only as a difference between readings. |
|[Interp](global.Interp) | |Get the Interp class, for running code in a child interpreter |

