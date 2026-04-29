TextSplit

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
