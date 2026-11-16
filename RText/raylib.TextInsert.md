Insert text at a byte position, moving the rest forward.  Result is limited to 1023 bytes; use TextInsertAlloc for longer text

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
