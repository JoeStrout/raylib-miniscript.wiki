Encode data to Base64 string NOTE: Returned string includes NULL terminator, considered on outputSize

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|data |  | |
|dataSize |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |string|

## Notes

## Example

```miniscript
data = "Hello, world!"
b64 = raylib.EncodeDataBase64(data, data.len)
print "Base64: " + b64
```
