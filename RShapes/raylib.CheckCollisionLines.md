Check collision between two line segments, each defined by two points; returns the intersection point (Vector2), or null if they do not intersect

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|startPos1 |  | |
|endPos1 |  | |
|startPos2 |  | |
|endPos2 |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
// result is [hit, collisionPoint] where hit is 0 or 1
result = raylib.CheckCollisionLines([0, 100], [400, 100], [200, 0], [200, 300])
if result[0] then print "Lines cross at: " + result[1]
```
