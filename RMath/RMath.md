## RMath

|Name | Parameters | Purpose |
|-----|------------|---------|
|[Clamp](raylib.Clamp) |**value**=0, **min**=0, **max**=1 |Clamp value to the range [min, max] |
|[Lerp](raylib.Lerp) |**start**=0, **end**=1, **amount**=0 |Linearly interpolate between start and end; amount 0 gives start, 1 gives end |
|[Normalize](raylib.Normalize) |**value**=0, **start**=0, **end**=1 |Map value from the range [start, end] to the range [0, 1] |
|[Remap](raylib.Remap) |**value**=0, **inputStart**=0, **inputEnd**=1, **outputStart**=0, **outputEnd**=1 |Remap input value within input range to output range |
|[Wrap](raylib.Wrap) |**value**=0, **min**=0, **max**=1 |Wrap value into the range [min, max) |
|[FloatEquals](raylib.FloatEquals) |**x**=0, **y**=0 |Return true (1) if x and y are almost equal (within a small relative tolerance), else false (0) |
|[Vector2Zero](raylib.Vector2Zero) | |Get a Vector2 map {x, y} with all components 0 |
|[Vector2One](raylib.Vector2One) | |Get a Vector2 map {x, y} with all components 1 |
|[Vector2Add](raylib.Vector2Add) |**v1**=[0, 0], **v2**=[0, 0] |Add two vectors (v1 + v2) |
|[Vector2AddValue](raylib.Vector2AddValue) |**v**=[0, 0], **add**=0 |Add a number to each component of vector v |
|[Vector2Subtract](raylib.Vector2Subtract) |**v1**=[0, 0], **v2**=[0, 0] |Subtract two vectors (v1 - v2) |
|[Vector2SubtractValue](raylib.Vector2SubtractValue) |**v**=[0, 0], **sub**=0 |Subtract a number from each component of vector v |
|[Vector2Length](raylib.Vector2Length) |**v**=[0, 0] |Calculate vector length |
|[Vector2LengthSqr](raylib.Vector2LengthSqr) |**v**=[0, 0] |Calculate vector squared length |
|[Vector2DotProduct](raylib.Vector2DotProduct) |**v1**=[0, 0], **v2**=[0, 0] |Calculate the dot product of two vectors |
|[Vector2CrossProduct](raylib.Vector2CrossProduct) |**v1**=[0, 0], **v2**=[0, 0] |Calculate the 2D cross product of two vectors (v1.x*v2.y - v1.y*v2.x) |
|[Vector2Distance](raylib.Vector2Distance) |**v1**=[0, 0], **v2**=[0, 0] |Calculate distance between two vectors |
|[Vector2DistanceSqr](raylib.Vector2DistanceSqr) |**v1**=[0, 0], **v2**=[0, 0] |Calculate squared distance between two vectors |
|[Vector2Angle](raylib.Vector2Angle) |**v1**=[0, 0], **v2**=[0, 0] |Calculate the signed angle (in radians) from v1 to v2, relative to the origin (0, 0). With positive X right and positive Y down, positive angles appear clockwise and negative angles appear counterclockwise |
|[Vector2LineAngle](raylib.Vector2LineAngle) |**start**=[0, 0], **end**=[0, 0] |Calculate the angle (in radians) of the line from start to end, i.e. -atan(end.y - start.y, end.x - start.x) |
|[Vector2Scale](raylib.Vector2Scale) |**v**=[0, 0], **scale**=1 |Scale vector (multiply by value) |
|[Vector2Multiply](raylib.Vector2Multiply) |**v1**=[0, 0], **v2**=[0, 0] |Multiply two vectors component-wise |
|[Vector2Negate](raylib.Vector2Negate) |**v**=[0, 0] |Negate vector |
|[Vector2Divide](raylib.Vector2Divide) |**v1**=[0, 0], **v2**=[0, 0] |Divide v1 by v2 component-wise |
|[Vector2Normalize](raylib.Vector2Normalize) |**v**=[0, 0] |Scale vector to length 1 (a zero vector is returned unchanged) |
|[Vector2Transform](raylib.Vector2Transform) |**v**=[0, 0], **mat**=MatrixIdentity |Transforms a Vector2 by a given Matrix |
|[Vector2Lerp](raylib.Vector2Lerp) |**v1**=[0, 0], **v2**=[0, 0], **amount**=0 |Calculate linear interpolation between two vectors |
|[Vector2Reflect](raylib.Vector2Reflect) |**v**=[0, 0], **normal**=[0, 1] |Calculate the reflection of v off a surface with the given normal |
|[Vector2Min](raylib.Vector2Min) |**v1**=[0, 0], **v2**=[0, 0] |Get min value for each pair of components |
|[Vector2Max](raylib.Vector2Max) |**v1**=[0, 0], **v2**=[0, 0] |Get max value for each pair of components |
|[Vector2Rotate](raylib.Vector2Rotate) |**v**=[0, 0], **angle**=0 |Rotate vector by angle (in radians) |
|[Vector2MoveTowards](raylib.Vector2MoveTowards) |**v**=[0, 0], **target**=[0, 0], **maxDistance**=0 |Move vector v towards target by at most maxDistance |
|[Vector2Invert](raylib.Vector2Invert) |**v**=[0, 0] |Get the component-wise reciprocal of the vector (1/x, 1/y) |
|[Vector2Clamp](raylib.Vector2Clamp) |**v**=[0, 0], **min**=[-1, -1], **max**=[1, 1] |Clamp the components of the vector between min and max values specified by the given vectors |
|[Vector2ClampValue](raylib.Vector2ClampValue) |**v**=[0, 0], **min**=0, **max**=1 |Clamp the magnitude of the vector between two min and max values |
|[Vector2Equals](raylib.Vector2Equals) |**p**=[0, 0], **q**=[0, 0] |Return true (1) if two vectors are almost equal (within a small relative tolerance), else false (0) |
|[Vector2Refract](raylib.Vector2Refract) |**v**=[0, 0], **n**=[0, 1], **r**=1 |Compute the direction of a refracted ray. v: normalized direction of the incoming ray; n: normalized normal vector of the interface between the two media; r: ratio of the refractive index of the medium the ray comes from to that of the medium on the other side |
|[Vector3Zero](raylib.Vector3Zero) | |Get a Vector3 map {x, y, z} with all components 0 |
|[Vector3One](raylib.Vector3One) | |Get a Vector3 map {x, y, z} with all components 1 |
|[Vector3Add](raylib.Vector3Add) |**v1**=[0, 0, 0], **v2**=[0, 0, 0] |Add two vectors |
|[Vector3AddValue](raylib.Vector3AddValue) |**v**=[0, 0, 0], **add**=0 |Add a number to each component of vector v |
|[Vector3Subtract](raylib.Vector3Subtract) |**v1**=[0, 0, 0], **v2**=[0, 0, 0] |Subtract two vectors |
|[Vector3SubtractValue](raylib.Vector3SubtractValue) |**v**=[0, 0, 0], **sub**=0 |Subtract a number from each component of vector v |
|[Vector3Scale](raylib.Vector3Scale) |**v**=[0, 0, 0], **scalar**=1 |Multiply vector by scalar |
|[Vector3Multiply](raylib.Vector3Multiply) |**v1**=[0, 0, 0], **v2**=[0, 0, 0] |Multiply two vectors component-wise |
|[Vector3CrossProduct](raylib.Vector3CrossProduct) |**v1**=[0, 0, 0], **v2**=[0, 0, 0] |Calculate two vectors cross product |
|[Vector3Perpendicular](raylib.Vector3Perpendicular) |**v**=[0, 0, 0] |Calculate a vector perpendicular to v |
|[Vector3Length](raylib.Vector3Length) |**v**=[0, 0, 0] |Calculate vector length |
|[Vector3LengthSqr](raylib.Vector3LengthSqr) |**v**=[0, 0, 0] |Calculate vector squared length |
|[Vector3DotProduct](raylib.Vector3DotProduct) |**v1**=[0, 0, 0], **v2**=[0, 0, 0] |Calculate the dot product of two vectors |
|[Vector3Distance](raylib.Vector3Distance) |**v1**=[0, 0, 0], **v2**=[0, 0, 0] |Calculate distance between two vectors |
|[Vector3DistanceSqr](raylib.Vector3DistanceSqr) |**v1**=[0, 0, 0], **v2**=[0, 0, 0] |Calculate squared distance between two vectors |
|[Vector3Angle](raylib.Vector3Angle) |**v1**=[0, 0, 0], **v2**=[0, 0, 0] |Calculate the angle (in radians) between two vectors |
|[Vector3Negate](raylib.Vector3Negate) |**v**=[0, 0, 0] |Negate provided vector (invert direction) |
|[Vector3Divide](raylib.Vector3Divide) |**v1**=[0, 0, 0], **v2**=[1, 1, 1] |Divide v1 by v2 component-wise |
|[Vector3Normalize](raylib.Vector3Normalize) |**v**=[0, 0, 0] |Scale vector to length 1 (a zero vector is returned unchanged) |
|[Vector3Project](raylib.Vector3Project) |**v1**=[0, 0, 0], **v2**=[0, 1, 0] |Calculate the projection of v1 onto v2 |
|[Vector3Reject](raylib.Vector3Reject) |**v1**=[0, 0, 0], **v2**=[0, 1, 0] |Calculate the rejection of v1 from v2: the part of v1 perpendicular to v2 |
|[Vector3OrthoNormalize](raylib.Vector3OrthoNormalize) |**v1**=[1, 0, 0], **v2**=[0, 1, 0] |Orthonormalize v1 and v2 (Gram-Schmidt); returns a map with keys v1 and v2, which are normalized and orthogonal to each other |
|[Vector3Transform](raylib.Vector3Transform) |**v**=[0, 0, 0], **mat**=MatrixIdentity |Transforms a Vector3 by a given Matrix |
|[Vector3RotateByQuaternion](raylib.Vector3RotateByQuaternion) |**v**=[0, 0, 0], **q**=QuaternionIdentity |Transform a vector by quaternion rotation |
|[Vector3RotateByAxisAngle](raylib.Vector3RotateByAxisAngle) |**v**=[0, 0, 0], **axis**=[0, 1, 0], **angle**=0 |Rotate vector v around axis by angle (in radians) |
|[Vector3MoveTowards](raylib.Vector3MoveTowards) |**v**=[0, 0, 0], **target**=[0, 0, 0], **maxDistance**=0 |Move vector v towards target by at most maxDistance |
|[Vector3Lerp](raylib.Vector3Lerp) |**v1**=[0, 0, 0], **v2**=[0, 0, 0], **amount**=0 |Calculate linear interpolation between two vectors |
|[Vector3CubicHermite](raylib.Vector3CubicHermite) |**v1**=[0, 0, 0], **tangent1**=[0, 0, 0], **v2**=[0, 0, 0], **tangent2**=[0, 0, 0], **amount**=0 |Calculate cubic hermite interpolation between two vectors and their tangents as described in the GLTF 2.0 specification: https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#interpolation-cubic |
|[Vector3Reflect](raylib.Vector3Reflect) |**v**=[0, 0, 0], **normal**=[0, 1, 0] |Calculate the reflection of v off a surface with the given normal |
|[Vector3Min](raylib.Vector3Min) |**v1**=[0, 0, 0], **v2**=[0, 0, 0] |Get min value for each pair of components |
|[Vector3Max](raylib.Vector3Max) |**v1**=[0, 0, 0], **v2**=[0, 0, 0] |Get max value for each pair of components |
|[Vector3Barycenter](raylib.Vector3Barycenter) |**p**=[0, 0, 0], **a**=[0, 0, 0], **b**=[0, 0, 0], **c**=[0, 0, 0] |Compute barycentric coordinates (u, v, w), returned as {x, y, z}, for point p with respect to triangle (a, b, c). Assumes p lies in the plane of the triangle |
|[Vector3Unproject](raylib.Vector3Unproject) |**source**=[0, 0, 0], **projection**=MatrixIdentity, **view**=MatrixIdentity |Unproject a point from normalized device coordinates (-1 to 1) into world space, using the given projection and view matrices |
|[Vector3ToFloatV](raylib.Vector3ToFloatV) |**v**=[0, 0, 0] |Get vector components as a list [x, y, z] |
|[Vector3Invert](raylib.Vector3Invert) |**v**=[0, 0, 0] |Get the component-wise reciprocal of the vector (1/x, 1/y, 1/z) |
|[Vector3Clamp](raylib.Vector3Clamp) |**v**=[0, 0, 0], **min**=[-1, -1, -1], **max**=[1, 1, 1] |Clamp the components of the vector between min and max values specified by the given vectors |
|[Vector3ClampValue](raylib.Vector3ClampValue) |**v**=[0, 0, 0], **min**=0, **max**=1 |Clamp the magnitude of the vector between min and max values |
|[Vector3Equals](raylib.Vector3Equals) |**p**=[0, 0, 0], **q**=[0, 0, 0] |Return true (1) if two vectors are almost equal (within a small relative tolerance), else false (0) |
|[Vector3Refract](raylib.Vector3Refract) |**v**=[0, 0, 0], **n**=[0, 1, 0], **r**=1 |Compute the direction of a refracted ray. v: normalized direction of the incoming ray; n: normalized normal vector of the interface between the two media; r: ratio of the refractive index of the medium the ray comes from to that of the medium on the other side |
|[Vector4Zero](raylib.Vector4Zero) | |Get a Vector4 map {x, y, z, w} with all components 0 |
|[Vector4One](raylib.Vector4One) | |Get a Vector4 map {x, y, z, w} with all components 1 |
|[Vector4Add](raylib.Vector4Add) |**v1**=[0, 0, 0, 0], **v2**=[0, 0, 0, 0] |Add two vectors |
|[Vector4AddValue](raylib.Vector4AddValue) |**v**=[0, 0, 0, 0], **add**=0 |Add a number to each component of vector v |
|[Vector4Subtract](raylib.Vector4Subtract) |**v1**=[0, 0, 0, 0], **v2**=[0, 0, 0, 0] |Subtract two vectors (v1 - v2) |
|[Vector4SubtractValue](raylib.Vector4SubtractValue) |**v**=[0, 0, 0, 0], **sub**=0 |Subtract a number from each component of vector v |
|[Vector4Length](raylib.Vector4Length) |**v**=[0, 0, 0, 0] |Calculate vector length |
|[Vector4LengthSqr](raylib.Vector4LengthSqr) |**v**=[0, 0, 0, 0] |Calculate vector squared length |
|[Vector4DotProduct](raylib.Vector4DotProduct) |**v1**=[0, 0, 0, 0], **v2**=[0, 0, 0, 0] |Calculate the dot product of two vectors |
|[Vector4Distance](raylib.Vector4Distance) |**v1**=[0, 0, 0, 0], **v2**=[0, 0, 0, 0] |Calculate distance between two vectors |
|[Vector4DistanceSqr](raylib.Vector4DistanceSqr) |**v1**=[0, 0, 0, 0], **v2**=[0, 0, 0, 0] |Calculate squared distance between two vectors |
|[Vector4Scale](raylib.Vector4Scale) |**v**=[0, 0, 0, 0], **scale**=1 |Scale vector components by value (multiply) |
|[Vector4Multiply](raylib.Vector4Multiply) |**v1**=[0, 0, 0, 0], **v2**=[0, 0, 0, 0] |Multiply two vectors component-wise |
|[Vector4Negate](raylib.Vector4Negate) |**v**=[0, 0, 0, 0] |Negate vector |
|[Vector4Divide](raylib.Vector4Divide) |**v1**=[0, 0, 0, 0], **v2**=[1, 1, 1, 1] |Divide v1 by v2 component-wise |
|[Vector4Normalize](raylib.Vector4Normalize) |**v**=[0, 0, 0, 0] |Scale vector to length 1 (a zero vector is returned unchanged) |
|[Vector4Min](raylib.Vector4Min) |**v1**=[0, 0, 0, 0], **v2**=[0, 0, 0, 0] |Get min value for each pair of components |
|[Vector4Max](raylib.Vector4Max) |**v1**=[0, 0, 0, 0], **v2**=[0, 0, 0, 0] |Get max value for each pair of components |
|[Vector4Lerp](raylib.Vector4Lerp) |**v1**=[0, 0, 0, 0], **v2**=[0, 0, 0, 0], **amount**=0 |Calculate linear interpolation between two vectors |
|[Vector4MoveTowards](raylib.Vector4MoveTowards) |**v**=[0, 0, 0, 0], **target**=[0, 0, 0, 0], **maxDistance**=0 |Move vector v towards target by at most maxDistance |
|[Vector4Invert](raylib.Vector4Invert) |**v**=[1, 1, 1, 1] |Get the component-wise reciprocal of the vector (1/x, 1/y, 1/z, 1/w) |
|[Vector4Equals](raylib.Vector4Equals) |**p**=[0, 0, 0, 0], **q**=[0, 0, 0, 0] |Return true (1) if two vectors are almost equal (within a small relative tolerance), else false (0) |
|[MatrixDeterminant](raylib.MatrixDeterminant) |**mat**=MatrixIdentity |Compute matrix determinant |
|[MatrixTrace](raylib.MatrixTrace) |**mat**=MatrixIdentity |Get the trace of the matrix (sum of the values along the diagonal) |
|[MatrixTranspose](raylib.MatrixTranspose) |**mat**=MatrixIdentity |Transpose provided matrix |
|[MatrixInvert](raylib.MatrixInvert) |**mat**=MatrixIdentity |Invert provided matrix |
|[MatrixIdentity](raylib.MatrixIdentity) | |Get identity matrix |
|[MatrixAdd](raylib.MatrixAdd) |**left**=MatrixIdentity, **right**=MatrixIdentity |Add two matrices |
|[MatrixSubtract](raylib.MatrixSubtract) |**left**=MatrixIdentity, **right**=MatrixIdentity |Subtract two matrices (left - right) |
|[MatrixMultiply](raylib.MatrixMultiply) |**left**=MatrixIdentity, **right**=MatrixIdentity |Multiply two matrices; note that the order of the arguments matters |
|[MatrixMultiplyValue](raylib.MatrixMultiplyValue) |**left**=MatrixIdentity, **value**=1 |Multiply matrix components by value |
|[MatrixTranslate](raylib.MatrixTranslate) |**x**=0, **y**=0, **z**=0 |Get translation matrix for offset (x, y, z) |
|[MatrixRotate](raylib.MatrixRotate) |**axis**=[0, 1, 0], **angle**=0 |Create rotation matrix from axis and angle (in radians) |
|[MatrixRotateX](raylib.MatrixRotateX) |**angle**=0 |Get rotation matrix about the X axis; angle is in radians |
|[MatrixRotateY](raylib.MatrixRotateY) |**angle**=0 |Get rotation matrix about the Y axis; angle is in radians |
|[MatrixRotateZ](raylib.MatrixRotateZ) |**angle**=0 |Get rotation matrix about the Z axis; angle is in radians |
|[MatrixRotateXYZ](raylib.MatrixRotateXYZ) |**angle**=[0, 0, 0] |Get xyz-rotation matrix; angle is a Vector3 of rotations about each axis, in radians |
|[MatrixRotateZYX](raylib.MatrixRotateZYX) |**angle**=[0, 0, 0] |Get zyx-rotation matrix; angle is a Vector3 of rotations about each axis, in radians |
|[MatrixScale](raylib.MatrixScale) |**x**=1, **y**=1, **z**=1 |Get scaling matrix for scale factors (x, y, z) |
|[MatrixFrustum](raylib.MatrixFrustum) |**left**=-1, **right**=1, **bottom**=-1, **top**=1, **nearPlane**=0.01, **farPlane**=1000 |Get perspective projection matrix |
|[MatrixPerspective](raylib.MatrixPerspective) |**fovY**=45.0 * DEG2RAD, **aspect**=1, **nearPlane**=0.01, **farPlane**=1000 |Get perspective projection matrix; fovY is the vertical field of view in radians |
|[MatrixOrtho](raylib.MatrixOrtho) |**left**=-1, **right**=1, **bottom**=-1, **top**=1, **nearPlane**=0.01, **farPlane**=1000 |Get orthographic projection matrix |
|[MatrixLookAt](raylib.MatrixLookAt) |**eye**=[0, 0, 1], **target**=[0, 0, 0], **up**=[0, 1, 0] |Get camera look-at matrix (view matrix) |
|[MatrixToFloatV](raylib.MatrixToFloatV) |**mat**=MatrixIdentity |Get matrix data as a flat list of 16 numbers, in column-major order |
|[MatrixCompose](raylib.MatrixCompose) |**translation**=[0, 0, 0], **rotation**=QuaternionIdentity, **scale**=[1, 1, 1] |Compose a transformation matrix from rotational, translational and scaling components |
|[MatrixDecompose](raylib.MatrixDecompose) |**mat**=MatrixIdentity |Decompose a transformation matrix into translation, rotation and scale (removing any shear); returns a map with keys translation (Vector3), rotation (Quaternion) and scale (Vector3) |
|[QuaternionAdd](raylib.QuaternionAdd) |**q1**=QuaternionIdentity, **q2**=QuaternionIdentity |Add two quaternions |
|[QuaternionAddValue](raylib.QuaternionAddValue) |**q**=QuaternionIdentity, **add**=0 |Add a number to each component of quaternion q |
|[QuaternionSubtract](raylib.QuaternionSubtract) |**q1**=QuaternionIdentity, **q2**=QuaternionIdentity |Subtract two quaternions |
|[QuaternionSubtractValue](raylib.QuaternionSubtractValue) |**q**=QuaternionIdentity, **sub**=0 |Subtract a number from each component of quaternion q |
|[QuaternionIdentity](raylib.QuaternionIdentity) | |Get identity quaternion |
|[QuaternionLength](raylib.QuaternionLength) |**q**=QuaternionIdentity |Compute the length of a quaternion |
|[QuaternionNormalize](raylib.QuaternionNormalize) |**q**=QuaternionIdentity |Normalize provided quaternion |
|[QuaternionInvert](raylib.QuaternionInvert) |**q**=QuaternionIdentity |Invert provided quaternion |
|[QuaternionMultiply](raylib.QuaternionMultiply) |**q1**=QuaternionIdentity, **q2**=QuaternionIdentity |Multiply two quaternions (q1 * q2) |
|[QuaternionScale](raylib.QuaternionScale) |**q**=QuaternionIdentity, **mul**=1 |Scale quaternion by float value |
|[QuaternionDivide](raylib.QuaternionDivide) |**q1**=QuaternionIdentity, **q2**=QuaternionIdentity |Divide q1 by q2 component-wise |
|[QuaternionLerp](raylib.QuaternionLerp) |**q1**=QuaternionIdentity, **q2**=QuaternionIdentity, **amount**=0 |Calculate linear interpolation between two quaternions |
|[QuaternionNlerp](raylib.QuaternionNlerp) |**q1**=QuaternionIdentity, **q2**=QuaternionIdentity, **amount**=0 |Calculate slerp-optimized interpolation between two quaternions |
|[QuaternionSlerp](raylib.QuaternionSlerp) |**q1**=QuaternionIdentity, **q2**=QuaternionIdentity, **amount**=0 |Calculate spherical linear interpolation between two quaternions |
|[QuaternionCubicHermiteSpline](raylib.QuaternionCubicHermiteSpline) |**q1**=QuaternionIdentity, **outTangent1**=QuaternionIdentity, **q2**=QuaternionIdentity, **inTangent2**=QuaternionIdentity, **t**=0 |Calculate quaternion cubic spline interpolation using Cubic Hermite Spline algorithm as described in the GLTF 2.0 specification: https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#interpolation-cubic |
|[QuaternionFromVector3ToVector3](raylib.QuaternionFromVector3ToVector3) |**from**=[1, 0, 0], **to**=[0, 1, 0] |Calculate quaternion based on the rotation from one vector to another |
|[QuaternionFromMatrix](raylib.QuaternionFromMatrix) |**mat**=MatrixIdentity |Get a quaternion for a given rotation matrix |
|[QuaternionToMatrix](raylib.QuaternionToMatrix) |**q**=QuaternionIdentity |Get a matrix for a given quaternion |
|[QuaternionFromAxisAngle](raylib.QuaternionFromAxisAngle) |**axis**=[0, 1, 0], **angle**=0 |Get rotation quaternion for an axis and angle (in radians) |
|[QuaternionToAxisAngle](raylib.QuaternionToAxisAngle) |**q**=QuaternionIdentity |Get the rotation axis and angle for a given quaternion; returns a map with keys axis (Vector3) and angle (in radians) |
|[QuaternionFromEuler](raylib.QuaternionFromEuler) |**pitch**=0, **yaw**=0, **roll**=0 |Get the quaternion equivalent to Euler angles (in radians): pitch (about X), yaw (about Y) and roll (about Z). Rotation order is ZYX |
|[QuaternionToEuler](raylib.QuaternionToEuler) |**q**=QuaternionIdentity |Get the Euler angles equivalent to quaternion, as a Vector3 of rotations (in radians) about the X, Y and Z axes |
|[QuaternionTransform](raylib.QuaternionTransform) |**q**=QuaternionIdentity, **mat**=MatrixIdentity |Transform a quaternion given a transformation matrix |
|[QuaternionEquals](raylib.QuaternionEquals) |**p**=QuaternionIdentity, **q**=QuaternionIdentity |Return true (1) if two quaternions are almost equal (within a small relative tolerance), else false (0) |

