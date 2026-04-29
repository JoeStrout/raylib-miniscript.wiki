ComputeSHA1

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
hash = raylib.ComputeSHA1(data)
print "SHA1 bytes: " + hash.len
```
