Replace the text between begin and end (keeping begin and end) with replacement, with no length limit; an empty or null replacement just removes it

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
result = raylib.TextReplaceBetweenAlloc("Hello [name] World", "[", "]", "Joe")
print result   // "Hello Joe World"
```
