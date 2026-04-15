Update model animation data (vertex buffers / bone matrices) for a specific pose NOTE 1: Request frame could be fractional, using a lerp interpolation between two frames NOTE 2: Updated vertex animation data is uploaded to GPU in case of CPU skinning, for GPU skinning, bone matrices are uploaded to shader on DrawModelEx()

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|model |  | |
|animation |  | |
|frame | 0 | |

## Return value

None.

## Notes

