Exit the program with the given result code (default 0)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|resultCode |  | |

## Return value

None.

## Notes

## Example

```miniscript
errorCode = 0
// ... do work; set errorCode on failure ...
if errorCode != 0 then exit errorCode
```
