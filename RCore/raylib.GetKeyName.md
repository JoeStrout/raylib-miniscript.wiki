Get the character a key types on the current keyboard layout (e.g. "q" for KEY_A on an AZERTY keyboard), or "" if none

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|key |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |string|

## Notes

## Example

```miniscript
name = raylib.GetKeyName(raylib.KEY_SPACE)
print "Key name: " + name   // prints "SPACE"
```
