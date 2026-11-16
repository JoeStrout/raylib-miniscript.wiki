Split text at each occurrence of delimiter (its first character only) into a list of at most 128 strings; null if delimiter is empty

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|text |  | |
|delimiter |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
parts = raylib.TextSplit("one,two,three", ",")
print parts   // ["one", "two", "three"]
```
