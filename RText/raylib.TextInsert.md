Insert text in a specific position, moves all text forward WARNING: Allocated memory must be manually freed

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|text |  | |
|insert |  | |
|position |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
// Insert "Beautiful " at position 6 in "Hello World"
result = raylib.TextInsert("Hello World", "Beautiful ", 6)
print result  // "Hello Beautiful World"
```
