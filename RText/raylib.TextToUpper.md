Get upper case version of provided string.  Only basic (ASCII) letters are converted; result is limited to 1023 bytes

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
result = raylib.TextToUpper("hello")
print result   // "HELLO"
```
