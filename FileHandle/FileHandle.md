## FileHandle

|Name | Parameters | Purpose |
|-----|------------|---------|
|[close](FileHandle.close) | |Close the file handle, writing any changes to the disk.  Returns 1 if closed, or 0 if it was already closed. |
|[isOpen](FileHandle.isOpen) | |Get whether the file handle is still open |
|[write](FileHandle.write) |**data** |Write a string to the file; returns the number of bytes written (0 on error) |
|[writeLine](FileHandle.writeLine) |**data** |Write a string followed by a newline to the file; returns the number of bytes written (0 on error) |
|[read](FileHandle.read) |**codePointCount**=-1 |Read up to codePointCount characters from the file (or all remaining if -1); returns null on failure |
|[readLine](FileHandle.readLine) | |Read the next line from the file, or null at the end of the file |
|[position](FileHandle.position) | |Get the current read/write position in the file (null if the file is closed) |
|[seek](FileHandle.seek) |**pos**=0 |Move the read/write position within the file |
|[position=](FileHandle.position=) |**pos**=0 |Move the read/write position within the file (same as seek) |
|[atEnd](FileHandle.atEnd) | |Get whether the file position is at the end of the file |

An open file is held in memory and written back to the disk when you `close` it.
A handle that is never closed never persists its changes.

