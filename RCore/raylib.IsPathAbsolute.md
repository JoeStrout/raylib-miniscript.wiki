Check if provided path is an absolute path

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|path |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

This is a pure string check; the path does not need to exist.

## Example

```miniscript
print raylib.IsPathAbsolute("/usr/bin")        // 1
print raylib.IsPathAbsolute("assets/main.ms")  // 0
```
