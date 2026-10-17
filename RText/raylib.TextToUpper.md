Get upper case version of provided string WARNING: Limited functionality, only basic characters set TODO: Support UTF-8 diacritics (á, ñ, ü...) to upper-case, check codepoints

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|text |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
result = raylib.TextToUpper("hello")
print result   // "HELLO"
```
