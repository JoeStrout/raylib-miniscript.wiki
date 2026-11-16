Get snake_case version of provided string.  Only basic (ASCII) characters are handled; result is limited to 1023 bytes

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
result = raylib.TextToSnake("helloWorld")
print result   // "hello_world"
```
