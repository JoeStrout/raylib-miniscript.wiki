Get PascalCase version of provided string (from snake_case).  Only basic (ASCII) characters are handled; result is limited to 1023 bytes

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
result = raylib.TextToPascal("hello world")
print result   // "HelloWorld"
```
