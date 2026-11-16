Move file from one directory to another; returns 0 on success. If destination directories do not exist, they are created. Not supported on web

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|srcPath |  | |
|dstPath |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
raylib.FileMove "temp/draft.txt", "final/draft.txt"
```
