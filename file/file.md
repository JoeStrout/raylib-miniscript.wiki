## file module

|Name | Parameters | Purpose |
|-----|------------|---------|
|[curdir](file.curdir) | |Get current working directory |
|[setdir](file.setdir) |**path** |Change current working directory |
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

