Export data to code (.h), returns true on success

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|data |  | |
|dataSize |  | |
|fileName |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
data = "Hello, world!"
raylib.ExportDataAsCode data, data.len, "data.h"
```
