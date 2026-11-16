Insert text at a byte position, moving the rest forward, with no length limit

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
