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
result = raylib.TextInsertAlloc("Hello World", " Beautiful", 5)
print result   // "Hello Beautiful World"
```
