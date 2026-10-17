Draw ring outline with line thickness

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|center | [100, 100] | |
|innerRadius | 20 | |
|outerRadius | 32 | |
|startAngle | 0 | |
|endAngle | 360 | |
|segments | 36 | |
|thick | 1.0 | |
|color | WHITE | |

## Return value

None.

## Notes

## Example

```miniscript
// Outline of a full ring, 2px thick
raylib.DrawRingLinesEx [400, 300], 40, 80, 0, 360, 48, 2, raylib.DARKGREEN
```
