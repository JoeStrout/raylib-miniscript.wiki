Returns src unchanged (dst is ignored, since MiniScript strings cannot be modified)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|dst |  | |
|src |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
// Copy one string to another
bytesCopied = raylib.TextCopy("destination", "Hello!")
print bytesCopied  // 6
```
