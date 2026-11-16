Export data (RawData, string, or list of byte values) to code (.h); if dataSize > 0, only that many bytes are exported. Returns true on success. Not supported on web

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
