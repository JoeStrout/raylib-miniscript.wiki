Set window minimum dimensions (FLAG_WINDOW_RESIZABLE)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|width |  | |
|height |  | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.SetConfigFlags raylib.FLAG_WINDOW_RESIZABLE
raylib.InitWindow 800, 600, "My Game"
raylib.SetWindowMinSize 400, 300
```
