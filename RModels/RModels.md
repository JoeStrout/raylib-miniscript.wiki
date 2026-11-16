## RModels

|Name | Parameters | Purpose |
|-----|------------|---------|
|[DrawLine3D](raylib.DrawLine3D) |**startPos**, **endPos**, **color**=WHITE |Draw a line in 3D world space |
|[DrawPoint3D](raylib.DrawPoint3D) |**position**, **color**=WHITE |Draw a point in 3D space (actually a very short line, as OpenGL ES 2.0 does not support point mode drawing) |
|[DrawCircle3D](raylib.DrawCircle3D) |**center**, **radius**=1.0, **rotationAxis**=[0, 1, 0], **rotationAngle**=0, **color**=WHITE |Draw a circle in 3D world space, rotated rotationAngle degrees around rotationAxis |
|[DrawTriangle3D](raylib.DrawTriangle3D) |**v1**, **v2**, **v3**, **color**=WHITE |Draw a color-filled triangle (vertices in counter-clockwise order!) |
|[DrawTriangleStrip3D](raylib.DrawTriangleStrip3D) |**points**, **color**=WHITE |Draw a triangle strip defined by a list of points (at least 3) |
|[DrawCube](raylib.DrawCube) |**position**, **width**=1.0, **height**=1.0, **length**=1.0, **color**=WHITE |Draw a cube; position is its center |
|[DrawCubeV](raylib.DrawCubeV) |**position**, **size**=[1, 1, 1], **color**=WHITE |Draw a cube, with its size given as a vector; position is its center |
|[DrawCubeWires](raylib.DrawCubeWires) |**position**, **width**=1.0, **height**=1.0, **length**=1.0, **color**=WHITE |Draw cube wires; position is the cube's center |
|[DrawCubeWiresV](raylib.DrawCubeWiresV) |**position**, **size**=[1, 1, 1], **color**=WHITE |Draw cube wires, with the size given as a vector; position is the cube's center |
|[DrawSphere](raylib.DrawSphere) |**centerPos**, **radius**=1.0, **color**=WHITE |Draw sphere |
|[DrawSphereEx](raylib.DrawSphereEx) |**centerPos**, **radius**=1.0, **rings**=16, **slices**=16, **color**=WHITE |Draw sphere with defined rings and slices |
|[DrawSphereWires](raylib.DrawSphereWires) |**centerPos**, **radius**=1.0, **rings**=16, **slices**=16, **color**=WHITE |Draw sphere wires |
|[DrawCylinder](raylib.DrawCylinder) |**position**, **radiusTop**=1.0, **radiusBottom**=1.0, **height**=2.0, **sides**=16, **color**=WHITE |Draw a cylinder. It can also be used for pyramids and cones |
|[DrawCylinderEx](raylib.DrawCylinderEx) |**startPos**, **endPos**, **startRadius**=1.0, **endRadius**=1.0, **sides**=16, **color**=WHITE |Draw a cylinder with base at startPos and top at endPos. It can also be used for pyramids and cones |
|[DrawCylinderWires](raylib.DrawCylinderWires) |**position**, **radiusTop**=1.0, **radiusBottom**=1.0, **height**=2.0, **sides**=16, **color**=WHITE |Draw a wired cylinder. It can also be used for pyramids and cones |
|[DrawCylinderWiresEx](raylib.DrawCylinderWiresEx) |**startPos**, **endPos**, **startRadius**=1.0, **endRadius**=1.0, **sides**=16, **color**=WHITE |Draw a wired cylinder with base at startPos and top at endPos. It can also be used for pyramids and cones |
|[DrawCapsule](raylib.DrawCapsule) |**startPos**, **endPos**, **radius**=1.0, **rings**=8, **slices**=16, **color**=WHITE |Draw a capsule with the center of its sphere caps at startPos and endPos |
|[DrawCapsuleWires](raylib.DrawCapsuleWires) |**startPos**, **endPos**, **radius**=1.0, **rings**=8, **slices**=16, **color**=WHITE |Draw capsule wires with the center of its sphere caps at startPos and endPos |
|[DrawPlane](raylib.DrawPlane) |**centerPos**, **size**=[1, 1], **color**=WHITE |Draw a plane |
|[DrawRay](raylib.DrawRay) |**ray**, **color**=WHITE |Draw a ray line |
|[DrawGrid](raylib.DrawGrid) |**slices**=10, **spacing**=1.0 |Draw a grid centered at (0, 0, 0) |
|[DrawBillboard](raylib.DrawBillboard) |**camera**, **texture**, **position**, **scale**=1.0, **tint**=WHITE |Draw a billboard |
|[DrawBillboardRec](raylib.DrawBillboardRec) |**camera**, **texture**, **rec**, **position**, **size**=[1, 1], **tint**=WHITE |Draw a billboard (part of a texture defined by a rectangle) |
|[DrawBillboardPro](raylib.DrawBillboardPro) |**camera**, **texture**, **rec**, **position**, **up**=[0, 1, 0], **size**=[1, 1], **origin**=[0.5, 0.5], **rotation**=0, **tint**=WHITE |Draw a billboard texture defined by source rectangle, with scaling and rotation (in degrees) |
|[LoadModel](raylib.LoadModel) |**fileName** |Load a model (meshes and materials) from a file. Returns null on failure |
|[LoadModelFromMesh](raylib.LoadModelFromMesh) |**mesh** |Load a model from a mesh (e.g. from MakeMesh or GenMeshCube), with a default material. The model takes ownership of the mesh's data: you can go on using the mesh while the model is loaded, but UnloadModel unloads it (and UnloadMesh of it does nothing).  Returns null if the mesh is unloaded or already part of a model |
|[IsModelValid](raylib.IsModelValid) |**model** |Check if model is valid (loaded in GPU, VAO/VBOs) |
|[UnloadModel](raylib.UnloadModel) |**model** |Unload a model and its meshes from memory (RAM and VRAM). Shaders and textures used by its materials are not unloaded, as they may be shared; unload those separately |
|[GetModelBoundingBox](raylib.GetModelBoundingBox) |**model** |Compute model bounding box limits (considers all meshes) |
|[DrawModel](raylib.DrawModel) |**model**, **position**=[0, 0, 0], **scale**=1.0, **tint**=WHITE |Draw a model (with texture if set) at a position and uniform scale |
|[DrawModelEx](raylib.DrawModelEx) |**model**, **position**=[0, 0, 0], **rotationAxis**=[0, 1, 0], **rotationAngle**=0, **scale**=[1, 1, 1], **tint**=WHITE |Draw a model with custom transform (rotationAngle in degrees) |
|[DrawModelWires](raylib.DrawModelWires) |**model**, **position**=[0, 0, 0], **scale**=1.0, **tint**=WHITE |Draw a model as wires (with texture if set) |
|[DrawModelWiresEx](raylib.DrawModelWiresEx) |**model**, **position**=[0, 0, 0], **rotationAxis**=[0, 1, 0], **rotationAngle**=0, **scale**=[1, 1, 1], **tint**=WHITE |Draw a model as wires, with custom transform (rotationAngle in degrees) |
|[DrawBoundingBox](raylib.DrawBoundingBox) |**box**, **color**=WHITE |Draw a bounding box with wires |
|[UploadMesh](raylib.UploadMesh) |**mesh**, **dynamic**=0 |Upload a mesh's vertex data to the GPU, into a VAO (if supported) and VBOs; set dynamic true for buffers you will update often. Meshes from MakeMesh and the GenMesh functions are already uploaded |
|[UpdateMeshBuffer](raylib.UpdateMeshBuffer) |**mesh**, **index**, **data**, **offset**=0 |Update one of a mesh's vertex buffers on the GPU. index is as for GetMeshBuffer (0 vertices, 1 texcoords, 2 normals, 3 colors, ... 6 indices ...); data is a RawData (raw bytes) or a list of numbers or of vectors/colors, packed to the buffer's element type; offset is in bytes. Only the GPU copy changes, not the data GetMeshBuffer returns |
|[MakeMesh](raylib.MakeMesh) |**vertices**, **indices**=null, **texcoords**=null, **normals**=null, **colors**=null, **dynamic**=0 |Make a mesh from vertex data: flat lists of numbers, lists of vectors/colors (one per vertex), or RawData. vertices is required (3 numbers per vertex); indices (3 per triangle, 0-65535), texcoords (2 per vertex), normals (3 per vertex) and colors (4 per vertex, 0-255) are optional. The mesh is uploaded to the GPU (with dynamic buffers if dynamic is true, for frequent UpdateMeshBuffer calls), ready to draw; UnloadMesh frees it |
|[GetMeshBuffer](raylib.GetMeshBuffer) |**mesh**, **index** |Get a copy of one of a mesh's vertex data arrays, as a flat list of numbers, by the same index UpdateMeshBuffer takes: 0 vertices, 1 texcoords, 2 normals, 3 colors, 4 tangents, 5 texcoords2, 6 indices, 7 boneIndices, 8 boneWeights. Returns null if the mesh has no such data |
|[UnloadMesh](raylib.UnloadMesh) |**mesh** |Unload mesh from memory (RAM and VRAM).  Does nothing for a mesh a model owns (from GetModelMesh, or given to LoadModelFromMesh): UnloadModel unloads that |
|[DrawMesh](raylib.DrawMesh) |**mesh**, **material**, **transform**=MatrixIdentity |Draw a 3D mesh with material and transform |
|[DrawMeshInstanced](raylib.DrawMeshInstanced) |**mesh**, **material**, **transforms** |Draw multiple mesh instances with material, one per matrix in the transforms list |
|[GetMeshBoundingBox](raylib.GetMeshBoundingBox) |**mesh** |Compute mesh bounding box limits, in the mesh's own coordinates (not transformed by any model transform) |
|[GenMeshTangents](raylib.GenMeshTangents) |**mesh** |Compute mesh tangents |
|[ExportMesh](raylib.ExportMesh) |**mesh**, **fileName** |Export mesh data to a file (e.g. .obj). Returns true on success |
|[ExportMeshAsCode](raylib.ExportMeshAsCode) |**mesh**, **fileName** |Export mesh as a C code file (.h) defining arrays of vertex attributes. Returns true on success |
|[GenMeshPoly](raylib.GenMeshPoly) |**sides**=6, **radius**=1.0 |Generate polygonal mesh |
|[GenMeshPlane](raylib.GenMeshPlane) |**width**=1.0, **length**=1.0, **resX**=1, **resZ**=1 |Generate plane mesh (with subdivisions) |
|[GenMeshCube](raylib.GenMeshCube) |**width**=1.0, **height**=1.0, **length**=1.0 |Generate cuboid mesh |
|[GenMeshSphere](raylib.GenMeshSphere) |**radius**=1.0, **rings**=16, **slices**=16 |Generate sphere mesh (standard sphere) |
|[GenMeshHemiSphere](raylib.GenMeshHemiSphere) |**radius**=1.0, **rings**=16, **slices**=16 |Generate hemisphere mesh (half sphere, no bottom cap) |
|[GenMeshCylinder](raylib.GenMeshCylinder) |**radius**=1.0, **height**=2.0, **slices**=16 |Generate cylinder mesh |
|[GenMeshCone](raylib.GenMeshCone) |**radius**=1.0, **height**=2.0, **slices**=16 |Generate cone/pyramid mesh |
|[GenMeshTorus](raylib.GenMeshTorus) |**radius**=1.0, **size**=0.5, **radSeg**=16, **sides**=16 |Generate torus mesh. The ring's center line has radius size/2; radius (clamped to 0.1-1) is the tube's radius relative to that |
|[GenMeshKnot](raylib.GenMeshKnot) |**radius**=1.0, **size**=0.5, **radSeg**=16, **sides**=16 |Generate trefoil knot mesh |
|[GenMeshHeightmap](raylib.GenMeshHeightmap) |**heightmap**, **size**=[1, 1, 1] |Generate a terrain mesh from a heightmap image; size is the mesh's size in world units (y being the maximum height) |
|[GenMeshCubicmap](raylib.GenMeshCubicmap) |**cubicmap**, **cubeSize**=[1, 1, 1] |Generate a mesh of cubes from a cubicmap image (white pixels become cubes, other pixels floor and ceiling), each cubeSize in size |
|[LoadMaterials](raylib.LoadMaterials) |**fileName** |Load materials from a model file. Returns a list of materials, or null on failure |
|[LoadMaterialDefault](raylib.LoadMaterialDefault) | |Load default material (Supports: DIFFUSE, SPECULAR, NORMAL maps) |
|[IsMaterialValid](raylib.IsMaterialValid) |**material** |Check if material is valid (map textures loaded in GPU) |
|[UnloadMaterial](raylib.UnloadMaterial) |**material** |Unload material from memory. Also unloads the shader and every texture map set on it, so don't unload those separately |
|[SetMaterialTexture](raylib.SetMaterialTexture) |**material**, **mapType**, **texture** |Set texture for a material map type (MATERIAL_MAP_DIFFUSE, MATERIAL_MAP_SPECULAR...). The material owns the new texture: UnloadMaterial unloads it. Any texture previously set on that map is not unloaded |
|[SetMaterialColor](raylib.SetMaterialColor) |**material**, **mapType**, **color**=WHITE |Set the color of one map (MATERIAL_MAP_DIFFUSE, MATERIAL_MAP_SPECULAR...) of a material. The diffuse color tints whatever is drawn with the material, multiplied with its texture. |
|[GetMaterialShader](raylib.GetMaterialShader) |**material** |Get the shader a material uses.  The material owns it: UnloadMaterial unloads it |
|[SetMaterialShader](raylib.SetMaterialShader) |**material**, **shader** |Set the shader a material uses.  The material takes ownership of it: UnloadMaterial unloads it |
|[GetMaterialShaderLocation](raylib.GetMaterialShaderLocation) |**material**, **uniformName** |Get the location of a uniform in a material's shader, or -1 |
|[GetMaterialShaderLocationAttrib](raylib.GetMaterialShaderLocationAttrib) |**material**, **attribName** |Get the location of a vertex attribute in a material's shader, or -1 |
|[SetMaterialShaderValue](raylib.SetMaterialShaderValue) |**material**, **locIndex**, **value**, **uniformType**=SHADER_UNIFORM_FLOAT |Set a uniform in a material's shader.  value is a number, a list of components, or a RawData; uniformType is a SHADER_UNIFORM_ constant |
|[SetMaterialShaderValueV](raylib.SetMaterialShaderValueV) |**material**, **locIndex**, **value**, **uniformType**=SHADER_UNIFORM_FLOAT, **count**=0 |Set a uniform array in a material's shader, from a list (of numbers or of vectors) or a RawData.  If count is 0, it is the number of elements in the list, or 1 for a RawData |
|[SetMaterialShaderValueMatrix](raylib.SetMaterialShaderValueMatrix) |**material**, **locIndex**, **mat** |Set a matrix uniform in a material's shader |
|[SetMaterialShaderValueTexture](raylib.SetMaterialShaderValueTexture) |**material**, **locIndex**, **texture** |Set a sampler2D uniform in a material's shader to a texture |
|[SetModelMeshMaterial](raylib.SetModelMeshMaterial) |**model**, **meshId**, **materialId** |Set the material for a mesh |
|[SetModelMaterialShader](raylib.SetModelMaterialShader) |**model**, **materialIndex**, **shader** |Set the shader of one material of a model. Use this to shade a model with a custom shader; BeginShaderMode does not affect DrawModel. The script keeps ownership of the shader and must unload it with UnloadShader. |
|[SetModelMaterialTexture](raylib.SetModelMaterialTexture) |**model**, **materialIndex**, **mapType**, **texture** |Set the texture of one map (MATERIAL_MAP_DIFFUSE, MATERIAL_MAP_SPECULAR...) of one material of a model. The script keeps ownership of the texture and must unload it with UnloadTexture. |
|[SetModelMaterialColor](raylib.SetModelMaterialColor) |**model**, **materialIndex**, **mapType**, **color**=WHITE |Set the color of one map (MATERIAL_MAP_DIFFUSE, MATERIAL_MAP_SPECULAR...) of one material of a model. The diffuse color tints the model, multiplied with the texture and the DrawModel tint. |
|[GetModelMesh](raylib.GetModelMesh) |**model**, **meshIndex**=0 |Get one of a model's meshes, for DrawMesh, GetRayCollisionMesh, GetMeshBoundingBox, GetMeshBuffer, UpdateMeshBuffer and the like. The model owns the mesh: UnloadMesh of it does nothing, and once the model is unloaded it reads as unloaded too. Functions that change the Mesh struct itself (GenMeshTangents, UploadMesh) do not affect the model; use them before LoadModelFromMesh |
|[GetModelTransform](raylib.GetModelTransform) |**model** |Get a model's local transform matrix, which DrawModel applies before the position, rotation and scale it is given |
|[SetModelTransform](raylib.SetModelTransform) |**model**, **transform** |Set a model's local transform matrix, which DrawModel applies before the position, rotation and scale it is given |
|[LoadModelAnimations](raylib.LoadModelAnimations) |**fileName** |Load model animations from a file. Returns a list of animations (maps with name, boneCount and keyframeCount), or null on failure; unload with UnloadModelAnimations |
|[UpdateModelAnimation](raylib.UpdateModelAnimation) |**model**, **animation**, **frame**=0 |Update model animation data (vertex buffers / bone matrices) to the pose at a given frame. frame may be fractional, interpolating between two frames. With CPU skinning the vertex data is uploaded to the GPU now; with GPU skinning, bone matrices go to the shader when the model is drawn |
|[UpdateModelAnimationEx](raylib.UpdateModelAnimationEx) |**model**, **animationA**, **frameA**=0, **animationB**, **frameB**=0, **blend**=0 |Update model animation data (vertex buffers / bone matrices) to a pose blending two animations at given frames (blend 0-1, 0 being all animationA). Frames may be fractional, interpolating between two frames. Not available on web |
|[UnloadModelAnimations](raylib.UnloadModelAnimations) |**animations** |Unload the list of animations LoadModelAnimations returned (passing any one of them unloads them all) |
|[IsModelAnimationValid](raylib.IsModelAnimationValid) |**model**, **animation** |Check whether an animation's skeleton matches a model's (only the number of bones and parent connections are checked) |
|[GetModelAnimationPose](raylib.GetModelAnimationPose) |**animation**, **frame**=0 |Get an animation's bone poses at one keyframe: a list of {translation, rotation, scale}, one per bone (in the order of the model's bones list). Returns null if the frame is out of range |
|[CheckCollisionSpheres](raylib.CheckCollisionSpheres) |**center1**, **radius1**, **center2**, **radius2** |Check collision between two spheres; returns true or false |
|[CheckCollisionBoxes](raylib.CheckCollisionBoxes) |**box1**, **box2** |Check collision between two bounding boxes (each defined by its min and max points); returns true or false |
|[CheckCollisionBoxSphere](raylib.CheckCollisionBoxSphere) |**box**, **center**, **radius** |Check collision between bounding box and sphere; returns true or false |
|[GetRayCollisionSphere](raylib.GetRayCollisionSphere) |**ray**, **center**, **radius** |Get collision info between ray and sphere, as a map with hit, distance, point and normal |
|[GetRayCollisionBox](raylib.GetRayCollisionBox) |**ray**, **box** |Get collision info between ray and bounding box, as a map with hit, distance, point and normal |
|[GetRayCollisionMesh](raylib.GetRayCollisionMesh) |**ray**, **mesh**, **transform**=MatrixIdentity |Get collision info between ray and mesh (placed by transform), as a map with hit, distance, point and normal |
|[GetRayCollisionTriangle](raylib.GetRayCollisionTriangle) |**ray**, **p1**, **p2**, **p3** |Get collision info between ray and triangle (points in counter-clockwise winding), as a map with hit, distance, point and normal |
|[GetRayCollisionQuad](raylib.GetRayCollisionQuad) |**ray**, **p1**, **p2**, **p3**, **p4** |Get collision info between ray and quad (points in counter-clockwise winding), as a map with hit, distance, point and normal |

