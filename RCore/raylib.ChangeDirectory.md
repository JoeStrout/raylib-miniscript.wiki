Change working directory, returns true on success

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|dirPath |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
success = raylib.ChangeDirectory("/home/user/myproject")
if success then
    print "Directory changed."
else
    print "Failed to change directory."
end if
```
