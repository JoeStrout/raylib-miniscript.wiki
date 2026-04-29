Delete a file or empty directory

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|path |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
import "file"
if file.exists("temp.txt") then file.delete "temp.txt"
```
