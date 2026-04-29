Set the seed for the random number generator

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|seed |  | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.SetRandomSeed 42
print raylib.GetRandomValue(1, 100)  // reproducible result
```
