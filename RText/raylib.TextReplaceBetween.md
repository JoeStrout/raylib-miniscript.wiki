Replace text between two specific strings REQUIRES: strncpy() NOTE: If (replacement == NULL) removes "begin"[ ]"end" text

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|text |  | |
|begin |  | |
|end |  | |
|replacement |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
result = raylib.TextReplaceBetween("Hello [name] World", "[", "]", "Joe")
print result   // "Hello Joe World"
```
