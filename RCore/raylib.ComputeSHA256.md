ComputeSHA256

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|data |  | |
|dataSize | 0 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
data = "Hello, world!"
hash = raylib.ComputeSHA256(data)
print "SHA256 bytes: " + hash.len
```
