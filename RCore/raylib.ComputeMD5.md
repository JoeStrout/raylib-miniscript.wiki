Compute the MD5 hash of data (as for ComputeCRC32), as a list of four 32-bit integers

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
hash = raylib.ComputeMD5(data)
print "MD5 bytes: " + hash.len
```
