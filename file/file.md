## file module

|Name | Parameters | Purpose |
|-----|------------|---------|
|[curdir](file.curdir) | |Get current working directory |
|[setdir](file.setdir) |**path** |Change the current working directory.  Returns null on success, or an error. |
|[curdir=](file.curdir=) |**value** |Change current working directory (same as setdir) |
|[children](file.children) |**path** |Get a list of file and directory names in the given directory (default: the current directory), or an error if it cannot be read |
|[name](file.name) |**path** |Get the filename (last path component) of a path string |
|[exists](file.exists) |**path** |Get whether a file or directory exists at the given path |
|[info](file.info) |**path** |Get a map of info (path, isDirectory, size, date) about the given path (default: the current directory), or null if it does not exist |
|[makedir](file.makedir) |**path** |Create a directory at the given path.  Returns null on success, or an error. |
|[parent](file.parent) |**path** |Get the parent directory of the given path |
|[child](file.child) |**parentPath**, **childName** |Combine a parent path and child name into a single path |
|[move](file.move) |**oldPath**, **newPath** |Move (rename) a file or directory, replacing any existing file at newPath.  Returns null on success, or an error. |
|[copy](file.copy) |**oldPath**, **newPath** |Copy a file, replacing any existing file at newPath.  Returns null on success, or an error. |
|[delete](file.delete) |**path** |Delete a file or empty directory.  Returns null on success, or an error. |
|[open](file.open) |**path**, **mode**="r+" |Open a file; returns a FileHandle, or an error on failure.  The default mode "r+" opens for reading and writing, creating the file if needed. |
|[readLines](file.readLines) |**path** |Read all lines from a text file, returning a list of strings (or an error if the file cannot be read) |
|[writeLines](file.writeLines) |**path**, **lines** |Write a list of strings (or one string) to a text file, a line each.  Returns null on success, or an error. |
|[loadRaw](file.loadRaw) |**path** |Load a binary file, returning a RawData object (or null on failure) |
|[saveRaw](file.saveRaw) |**path**, **data** |Save a RawData object to a binary file.  Returns null on success, or an error. |
|[enterSandbox](file.enterSandbox) | |Enter sandbox mode (one-way; there is no way back) |
|[mountAppData](file.mountAppData) |**mountName**="usr", **folderName** |Mount a folder of this application's own data as /usr or /usr2; returns true on success.  Removed by enterSandbox |
|[mountHost](file.mountHost) |**hostPath**="", **mountName**="usr" |Mount a host folder or zip archive as /usr or /usr2, and remember it; returns true on success.  Only the trusted interpreter may call this |
|[mountBytes](file.mountBytes) |**data**, **mountName**="usr" |Mount a zip archive held in a RawData as /usr or /usr2, read-only; returns true on success.  Only the trusted interpreter may call this |
|[isMounted](file.isMounted) |**mountName**="usr" |Whether a disk is mounted as /usr or /usr2 |
|[unmount](file.unmount) |**mountName**="usr" |Unmount /usr or /usr2; returns true on success.  Removed by enterSandbox |
|[droppedFiles](file.droppedFiles) | |Files the user has dropped on the window: [{name, isDirectory}] |
|[dropPosition](file.dropPosition) | |Where in the window the last drop landed: {x, y} |
|[mountDropped](file.mountDropped) |**index**=0, **mountName**="usr" |Mount one of the dropped files (by index into droppedFiles) as /usr or /usr2; returns true on success.  Removed by enterSandbox |
|[clearDroppedFiles](file.clearDroppedFiles) | |Forget the dropped files (the next drop clears them anyway).  Removed by enterSandbox |

Once [enterSandbox](file.enterSandbox) has been called, paths are virtual: they
are always `/`-separated, name one of the mounted disks, and reach nothing else.
Before that, they are ordinary host paths.

