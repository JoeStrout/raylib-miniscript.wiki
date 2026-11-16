Decode a Base64 string into a RawData, or null

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|text |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
b64 = "SGVsbG8sIHdvcmxkIQ=="
decoded = raylib.DecodeDataBase64(b64)
print "Decoded bytes: " + decoded.len
```
