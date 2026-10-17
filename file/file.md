## file module

|Name | Parameters | Purpose |
|-----|------------|---------|
|[curdir](file.curdir) | |Get current working directory |
|[setdir](file.setdir) |**path** |Change current working directory |
|[curdir=](file.curdir=) |**path** |Change current working directory (same as setdir) |
|[children](file.children) |**path** |Get list of file and directory names in the given directory |
|[name](file.name) |**path** |Get the filename (last path component) of a path string |
|[exists](file.exists) |**path** |Get whether a file or directory exists at the given path |
|[info](file.info) |**path** |Get a map of info (path, isDirectory, size, date) about the given path |
|[makedir](file.makedir) |**path** |Create a directory at the given path |
|[parent](file.parent) |**path** |Get the parent directory of the given path |
|[child](file.child) |**parentPath**, **childName** |Combine a parent path and child name into a single path |
|[move](file.move) |**oldPath**, **newPath** |Move (rename) a file or directory |
|[copy](file.copy) |**oldPath**, **newPath** |Copy a file |
|[delete](file.delete) |**path** |Delete a file or empty directory |
|[open](file.open) |**path**, **mode**="r+" |Open a file; returns a FileHandle, or null on failure |
|[readLines](file.readLines) |**path** |Read all lines from a text file, returning a list of strings |
|[writeLines](file.writeLines) |**path**, **lines** |Write a list of strings (or a single string) to a text file |
|[loadRaw](file.loadRaw) |**path** |Load a binary file, returning a RawData object |
|[saveRaw](file.saveRaw) |**path**, **data** |Save a RawData object to a binary file |
|[enterSandbox](file.enterSandbox) | |Enter sandbox mode (one-way; there is no way back) |
|[mountAppData](file.mountAppData) |**mountName**="usr", **folderName** |Mount a folder of this application's own data as /usr or /usr2 |
|[unmount](file.unmount) |**mountName**="usr" |Unmount /usr or /usr2 |
|[droppedFiles](file.droppedFiles) | |Files the user has dropped on the window: [{name, isDirectory}] |
|[dropPosition](file.dropPosition) | |Where in the window the last drop landed: {x, y} |
|[mountDropped](file.mountDropped) |**index**=0, **mountName**="usr" |Mount one of those dropped files as /usr or /usr2 |
|[clearDroppedFiles](file.clearDroppedFiles) | |Forget the dropped files (the next drop clears them anyway) |

Once [enterSandbox](file.enterSandbox) has been called, paths are virtual: they
are always `/`-separated, name one of the mounted disks, and reach nothing else.
Before that, they are ordinary host paths.

