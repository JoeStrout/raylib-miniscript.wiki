Check if file name is valid for the platform/OS

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|fileName |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
names = ["my_save.dat", "bad/name", "score.txt"]
for name in names
    if raylib.IsFileNameValid(name) then
        print name + " is valid"
    else
        print name + " is INVALID"
    end if
end for
```
