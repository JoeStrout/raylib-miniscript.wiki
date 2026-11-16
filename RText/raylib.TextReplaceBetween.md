Replace the text between begin and end (keeping begin and end) with replacement; an empty or null replacement just removes it.  Result is limited to 1023 bytes; use TextReplaceBetweenAlloc for longer text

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
