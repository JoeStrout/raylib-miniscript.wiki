Update model animation data (vertex buffers / bone matrices) for a specific pose, defined by two different animations at specific frames blended together NOTE 1: Request frames could be fractional, using a lerp interpolation between two frames NOTE 2: Updated vertex animation data is uploaded to GPU in case of CPU skinning, for GPU skinning, bone matrices are uploaded to shader on DrawModelEx()

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|model |  | |
|animationA |  | |
|frameA | 0 | |
|animationB |  | |
|frameB | 0 | |
|blend | 0 | |

## Return value

None.

## Notes

