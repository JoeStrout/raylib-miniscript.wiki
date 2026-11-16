## RShapes

|Name | Parameters | Purpose |
|-----|------------|---------|
|[DrawPixel](raylib.DrawPixel) |**posX**=0, **posY**=0, **color**=WHITE |Draw a pixel |
|[DrawPixelV](raylib.DrawPixelV) |**position**=[0, 0], **color**=WHITE |Draw a pixel at a Vector2 position |
|[DrawLine](raylib.DrawLine) |**startPosX**=0, **startPosY**=0, **endPosX**=0, **endPosY**=0, **color**=WHITE |Draw a 1-pixel line between two points |
|[DrawLineV](raylib.DrawLineV) |**startPos**=[0, 0], **endPos**=[0, 0], **color**=WHITE |Draw a 1-pixel line between two Vector2 points |
|[DrawLineEx](raylib.DrawLineEx) |**startPos**=[0, 0], **endPos**=[0, 0], **thick**=1, **color**=WHITE |Draw a line with the given thickness |
|[DrawCircle](raylib.DrawCircle) |**centerX**=100, **centerY**=100, **radius**=32, **color**=WHITE |Draw a color-filled circle |
|[DrawCircleV](raylib.DrawCircleV) |**center**=[100, 100], **radius**=32, **color**=WHITE |Draw a color-filled circle at a Vector2 center |
|[DrawCircleLines](raylib.DrawCircleLines) |**centerX**=100, **centerY**=100, **radius**=32, **color**=WHITE |Draw circle outline |
|[DrawEllipse](raylib.DrawEllipse) |**centerX**=100, **centerY**=100, **radiusH**=32, **radiusV**=32, **color**=WHITE |Draw ellipse |
|[DrawEllipseLines](raylib.DrawEllipseLines) |**centerX**=100, **centerY**=100, **radiusH**=32, **radiusV**=32, **color**=WHITE |Draw ellipse outline |
|[DrawRing](raylib.DrawRing) |**center**=[100, 100], **innerRadius**=20, **outerRadius**=32, **startAngle**=0, **endAngle**=360, **segments**=36, **color**=WHITE |Draw ring |
|[DrawRingLines](raylib.DrawRingLines) |**center**=[100, 100], **innerRadius**=20, **outerRadius**=32, **startAngle**=0, **endAngle**=360, **segments**=36, **color**=WHITE |Draw ring outline |
|[DrawRingLinesEx](raylib.DrawRingLinesEx) |**center**=[100, 100], **innerRadius**=20, **outerRadius**=32, **startAngle**=0, **endAngle**=360, **segments**=36, **thick**=1.0, **color**=WHITE |Draw ring outline with line thickness |
|[DrawRectangle](raylib.DrawRectangle) |**x**=0, **y**=0, **width**=256, **height**=256, **color**=WHITE |Draw a color-filled rectangle |
|[DrawRectangleV](raylib.DrawRectangleV) |**position**=[0, 0], **size**=[256, 256], **color**=WHITE |Draw a color-filled rectangle given Vector2 position and size |
|[DrawRectangleRec](raylib.DrawRectangleRec) |**rec**, **color**=WHITE |Draw a color-filled rectangle given a Rectangle |
|[DrawRectanglePro](raylib.DrawRectanglePro) |**rec**, **origin**=[0, 0], **rotation**=0, **color**=WHITE |Draw a color-filled rectangle, rotated (in degrees) around the given origin (relative to the rectangle's top-left corner) |
|[DrawRectangleLines](raylib.DrawRectangleLines) |**x**=0, **y**=0, **width**=256, **height**=256, **color** |Draw rectangle outline |
|[DrawRectangleLinesEx](raylib.DrawRectangleLinesEx) |**rec**, **thick**=1, **color**=WHITE |Draw rectangle outline with line thickness |
|[DrawRectangleRounded](raylib.DrawRectangleRounded) |**rec**, **roundness**=0.5, **segments**=36, **color**=WHITE |Draw rectangle with rounded edges; roundness ranges from 0 to 1 |
|[DrawRectangleRoundedLines](raylib.DrawRectangleRoundedLines) |**rec**, **roundness**=0.5, **segments**=36, **color**=WHITE |Draw outline of a rectangle with rounded edges |
|[DrawRectangleGradientV](raylib.DrawRectangleGradientV) |**posX**=0, **posY**=0, **width**=256, **height**=256, **color1**=WHITE, **color2**=BLACK |Draw a vertical-gradient-filled rectangle |
|[DrawRectangleGradientH](raylib.DrawRectangleGradientH) |**posX**=0, **posY**=0, **width**=256, **height**=256, **color1**=WHITE, **color2**=BLACK |Draw a horizontal-gradient-filled rectangle |
|[DrawRectangleGradientEx](raylib.DrawRectangleGradientEx) |**rec**, **col1**, **col2**, **col3**, **col4** |Draw a gradient-filled rectangle with custom corner colors, in counter-clockwise order starting from the top-left |
|[DrawTriangle](raylib.DrawTriangle) |**v1**, **v2**, **v3**, **color**=WHITE |Draw a color-filled triangle; vertices may be given in either winding order |
|[DrawTriangleGradient](raylib.DrawTriangleGradient) |**v1**, **v2**, **v3**, **c1**, **c2**, **c3** |Draw triangle with interpolated colors; vertices must be in counter-clockwise order |
|[DrawTriangleLines](raylib.DrawTriangleLines) |**v1**, **v2**, **v3**, **color**=WHITE |Draw a triangle outline |
|[DrawTriangleLinesEx](raylib.DrawTriangleLinesEx) |**v1**, **v2**, **v3**, **thick**=1.0, **color**=WHITE |Draw a triangle outline with line thickness; vertices must be in counter-clockwise order |
|[DrawPoly](raylib.DrawPoly) |**center**=[100, 100], **sides**=6, **radius**=32, **rotation**=0, **color**=WHITE |Draw a filled regular polygon with the given number of sides |
|[DrawPolyLines](raylib.DrawPolyLines) |**center**=[100, 100], **sides**=6, **radius**=32, **rotation**=0, **color**=WHITE |Draw the outline of a regular polygon with the given number of sides |
|[DrawPolyLinesEx](raylib.DrawPolyLinesEx) |**center**=[100, 100], **sides**=6, **radius**=32, **rotation**=0, **thick**=1, **color**=WHITE |Draw the outline of a regular polygon with the given number of sides and line thickness |
|[CheckCollisionRecs](raylib.CheckCollisionRecs) |**rec1**, **rec2** |Check collision between two rectangles |
|[CheckCollisionCircles](raylib.CheckCollisionCircles) |**center1**, **radius1**, **center2**, **radius2** |Check collision between two circles |
|[CheckCollisionCircleRec](raylib.CheckCollisionCircleRec) |**center**, **radius**, **rec** |Check collision between circle and rectangle |
|[CheckCollisionPointRec](raylib.CheckCollisionPointRec) |**point**, **rec** |Check if point is inside rectangle |
|[CheckCollisionPointCircle](raylib.CheckCollisionPointCircle) |**point**, **center**, **radius** |Check if point is inside circle |
|[CheckCollisionPointTriangle](raylib.CheckCollisionPointTriangle) |**point**, **p1**, **p2**, **p3** |Check if point is inside a triangle defined by three points (p1, p2, p3) |
|[GetCollisionRec](raylib.GetCollisionRec) |**rec1**, **rec2** |Get the overlapping rectangle of two rectangles (zero size if they do not overlap) |
|[CheckCollisionCircleLine](raylib.CheckCollisionCircleLine) |**center**, **radius**, **p1**, **p2** |Check if circle collides with the line segment between points p1 and p2 |
|[CheckCollisionLines](raylib.CheckCollisionLines) |**startPos1**, **endPos1**, **startPos2**, **endPos2** |Check collision between two line segments, each defined by two points; returns the intersection point (Vector2), or null if they do not intersect |
|[CheckCollisionPointLine](raylib.CheckCollisionPointLine) |**point**, **p1**, **p2**, **threshold** |Check if point lies on the line segment between points p1 and p2, within a margin of threshold pixels |
|[CheckCollisionPointPoly](raylib.CheckCollisionPointPoly) |**point**, **points** |Check if point is within a polygon described by a list of vertices (returns false if fewer than 3 points) |
|[DrawCircleGradient](raylib.DrawCircleGradient) |**centerX**=0, **centerY**=0, **radius**=10.0, **colorInner**=WHITE, **colorOuter**=BLACK |Draw a gradient-filled circle |
|[DrawCircleLinesV](raylib.DrawCircleLinesV) |**center**, **radius**=10.0, **color**=WHITE |Draw circle outline at a Vector2 center |
|[DrawCircleLinesEx](raylib.DrawCircleLinesEx) |**center**, **radius**=10.0, **thick**=1.0, **color**=WHITE |Draw circle outline with line thickness |
|[DrawCircleSector](raylib.DrawCircleSector) |**center**, **radius**=10.0, **startAngle**=0, **endAngle**=90.0, **segments**=36, **color**=WHITE |Draw a piece of a circle |
|[DrawCircleSectorLines](raylib.DrawCircleSectorLines) |**center**, **radius**=10.0, **startAngle**=0, **endAngle**=90.0, **segments**=36, **color**=WHITE |Draw the outline of a piece of a circle |
|[DrawCircleSectorLinesEx](raylib.DrawCircleSectorLinesEx) |**center**, **radius**=10.0, **startAngle**=0, **endAngle**=90.0, **segments**=36, **thick**=1.0, **color**=WHITE |Draw the outline of a piece of a circle, with line thickness |
|[DrawEllipseV](raylib.DrawEllipseV) |**center**, **radiusH**=10.0, **radiusV**=5.0, **color**=WHITE |Draw ellipse at a Vector2 center |
|[DrawEllipseLinesV](raylib.DrawEllipseLinesV) |**center**, **radiusH**=10.0, **radiusV**=5.0, **color**=WHITE |Draw ellipse outline at a Vector2 center |
|[DrawEllipseLinesEx](raylib.DrawEllipseLinesEx) |**center**, **radiusH**=10.0, **radiusV**=5.0, **thick**=1.0, **color**=WHITE |Draw ellipse outline with line thickness |
|[DrawLineBezier](raylib.DrawLineBezier) |**startPos**, **endPos**, **thick**=1.0, **color**=WHITE |Draw a line using cubic-bezier ease-in-out interpolation (no control points needed) |
|[DrawLineDashed](raylib.DrawLineDashed) |**startPos**, **endPos**, **dashSize**, **spaceSize**, **color**=WHITE |Draw a dashed line |
|[DrawLineStrip](raylib.DrawLineStrip) |**points**, **color**=WHITE |Draw a sequence of connected lines through a list of points |
|[DrawRectangleRoundedLinesEx](raylib.DrawRectangleRoundedLinesEx) |**rec**, **roundness**=0.0, **segments**=0, **thick**=1.0, **color**=WHITE |Draw outline of a rectangle with rounded edges, with line thickness |
|[DrawSplineLinear](raylib.DrawSplineLinear) |**points**, **thick**=1.0, **color**=WHITE |Draw spline through a list of points: Linear, minimum 2 points |
|[DrawSplineBasis](raylib.DrawSplineBasis) |**points**, **thick**=1.0, **color**=WHITE |Draw spline from a list of points: B-Spline, minimum 4 points |
|[DrawSplineCatmullRom](raylib.DrawSplineCatmullRom) |**points**, **thick**=1.0, **color**=WHITE |Draw spline from a list of points: Catmull-Rom, minimum 4 points |
|[DrawSplineBezierQuadratic](raylib.DrawSplineBezierQuadratic) |**points**, **thick**=1.0, **color**=WHITE |Draw spline from a list of points: Quadratic Bezier, minimum 3 points (1 control point): [p1, c2, p3, c4...] |
|[DrawSplineBezierCubic](raylib.DrawSplineBezierCubic) |**points**, **thick**=1.0, **color**=WHITE |Draw spline from a list of points: Cubic Bezier, minimum 4 points (2 control points): [p1, c2, c3, p4, c5, c6...] |
|[DrawSplineSegmentLinear](raylib.DrawSplineSegmentLinear) |**p1**, **p2**, **thick**=1.0, **color**=WHITE |Draw spline segment: Linear, 2 points |
|[DrawSplineSegmentBasis](raylib.DrawSplineSegmentBasis) |**p1**, **p2**, **p3**, **p4**, **thick**=1.0, **color**=WHITE |Draw spline segment: B-Spline, 4 points |
|[DrawSplineSegmentCatmullRom](raylib.DrawSplineSegmentCatmullRom) |**p1**, **p2**, **p3**, **p4**, **thick**=1.0, **color**=WHITE |Draw spline segment: Catmull-Rom, 4 points |
|[DrawSplineSegmentBezierQuadratic](raylib.DrawSplineSegmentBezierQuadratic) |**p1**, **p2**, **p3**, **thick**=1.0, **color**=WHITE |Draw spline segment: Quadratic Bezier, 2 points (p1, p3) and 1 control point (p2) |
|[DrawSplineSegmentBezierCubic](raylib.DrawSplineSegmentBezierCubic) |**p1**, **p2**, **p3**, **p4**, **thick**=1.0, **color**=WHITE |Draw spline segment: Cubic Bezier, 2 points (p1, p4) and 2 control points (p2, p3) |
|[GetSplinePointLinear](raylib.GetSplinePointLinear) |**startPos**, **endPos**, **t** |Get spline point (map with x, y) for a given t from 0 to 1: Linear |
|[GetSplinePointBasis](raylib.GetSplinePointBasis) |**p1**, **p2**, **p3**, **p4**, **t** |Get spline point (map with x, y) for a given t from 0 to 1: B-Spline |
|[GetSplinePointCatmullRom](raylib.GetSplinePointCatmullRom) |**p1**, **p2**, **p3**, **p4**, **t** |Get spline point (map with x, y) for a given t from 0 to 1: Catmull-Rom |
|[GetSplinePointBezierQuadratic](raylib.GetSplinePointBezierQuadratic) |**p1**, **c2**, **p3**, **t** |Get spline point (map with x, y) for a given t from 0 to 1: Quadratic Bezier |
|[GetSplinePointBezierCubic](raylib.GetSplinePointBezierCubic) |**p1**, **c2**, **c3**, **p4**, **t** |Get spline point (map with x, y) for a given t from 0 to 1: Cubic Bezier |
|[DrawTriangleFan](raylib.DrawTriangleFan) |**points**, **color**=WHITE |Draw a triangle fan defined by a list of points (minimum 3). The first point is the center, shared by all triangles; the following points should be in counter-clockwise order |
|[DrawTriangleStrip](raylib.DrawTriangleStrip) |**points**, **color**=WHITE |Draw a triangle strip defined by a list of points (minimum 3); each new point forms a triangle with the previous two |
|[SetShapesTexture](raylib.SetShapesTexture) |**texture**, **rec** |Set texture and source rectangle to be used for shapes drawing. Useful for batching: e.g. pointing at a white area of a font texture lets shapes and text draw in a single draw call |
|[GetShapesTexture](raylib.GetShapesTexture) | |Get texture that is used for shapes drawing |
|[GetShapesTextureRectangle](raylib.GetShapesTextureRectangle) | |Get texture source rectangle that is used for shapes drawing |

