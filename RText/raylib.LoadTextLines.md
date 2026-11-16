Split text into a list of lines, at each line feed

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|text |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
// Split a multi-line string into individual lines
text = "line one" + char(10) + "line two" + char(10) + "line three"
lines = raylib.LoadTextLines(text)
for line in lines
    print line
end for
```
