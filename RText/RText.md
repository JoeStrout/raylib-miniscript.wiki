## RText

|Name | Parameters | Purpose |
|-----|------------|---------|
|[LoadFont](raylib.LoadFont) |**fileName** |Load a Font from file into GPU memory (VRAM).  Returns null on failure |
|[LoadFontEx](raylib.LoadFontEx) |**fileName**, **fontSize**=20, **codepoints**=null, **codepointCount**=0 |Load a font from file at fontSize (in pixels of height), with the given codepoints (a list of ints or a string of characters); null codepoints loads the default character set (32..126).  codepointCount is ignored.  Returns null on failure |
|[LoadFontFromImage](raylib.LoadFontFromImage) |**image**, **key**=Color{255, 0, 255, 255}, **firstChar**=32 |Load a font from an Image (XNA style): glyphs separated by key color, starting at firstChar (a codepoint or a one-character string) |
|[IsFontValid](raylib.IsFontValid) |**font** |Check if font is valid (font data loaded).  WARNING: GPU texture not checked |
|[UnloadFont](raylib.UnloadFont) |**font** |Unload Font from GPU memory (VRAM) |
|[MakeFont](raylib.MakeFont) |**baseSize**, **glyphs**, **recs**, **texture**, **glyphPadding**=0 |Build a Font from its parts, e.g. for an SDF font.  glyphs is a list of maps (value, offsetX, offsetY, advanceX, image), recs a matching list of each glyph's rectangle in texture.  The font takes over texture, so UnloadFont unloads it; glyph images are copied.  Returns null if the lists are empty or differ in length, or the font is not valid |
|[DrawFPS](raylib.DrawFPS) |**posX**=0, **posY**=0 |Draw current FPS, using the default font |
|[DrawText](raylib.DrawText) |**text**, **posX**=0, **posY**=0, **fontSize**=20, **color**=BLACK |Draw text using the default font.  If fontSize is smaller than the font's base size (10), the base size is used.  Character spacing is proportional to fontSize |
|[DrawTextEx](raylib.DrawTextEx) |**font**, **text**, **position**=[0, 0], **fontSize**=20, **spacing**=0, **tint**=BLACK |Draw text using Font.  Character spacing is NOT proportional to fontSize |
|[DrawTextPro](raylib.DrawTextPro) |**font**, **text**, **position**=[0, 0], **origin**=[0, 0], **rotation**=0, **fontSize**=20, **spacing**=0, **tint**=BLACK |Draw text using Font, rotated (in degrees) around origin |
|[DrawTextCodepoint](raylib.DrawTextCodepoint) |**font**, **codepoint**, **position**=[0, 0], **fontSize**=20, **tint**=BLACK |Draw one character, given as an int codepoint |
|[MeasureText](raylib.MeasureText) |**text**, **fontSize**=20 |Measure text width in pixels, for the default font |
|[MeasureTextEx](raylib.MeasureTextEx) |**font**, **text**, **fontSize**=20, **spacing**=0 |Measure text size for Font; returns a map with x (width) and y (height) |
|[MeasureTextCodepoints](raylib.MeasureTextCodepoints) |**font**, **codepoints**, **fontSize**=20, **spacing**=0 |Measure size of codepoints (a list of ints or a string) for Font; returns a map with x (width) and y (height) |
|[GetGlyphIndex](raylib.GetGlyphIndex) |**font**, **codepoint** |Get the glyph index of a Unicode codepoint in font.  If codepoint is not found in the font, it falls back to '?' |
|[GetFontDefault](raylib.GetFontDefault) | |Get the default font |
|[SetTextLineSpacing](raylib.SetTextLineSpacing) |**spacing** |Set vertical line spacing when drawing with line-breaks |
|[GetGlyphAtlasRec](raylib.GetGlyphAtlasRec) |**font**, **codepoint** |Get glyph rectangle in font atlas for a codepoint (Unicode character).  If codepoint is not found in the font, it falls back to '?' |
|[GetGlyphInfo](raylib.GetGlyphInfo) |**font**, **codepoint** |Get glyph info for a codepoint (Unicode character), as a map with value, offsetX, offsetY, advanceX and image.  If codepoint is not found in the font, it falls back to '?' |
|[GetCodepointCount](raylib.GetCodepointCount) |**text** |Get the number of characters (codepoints) in text.  An invalid UTF-8 sequence counts as one '?' (0x3f) codepoint |
|[CodepointToUTF8](raylib.CodepointToUTF8) |**codepoint** |Get the character for a Unicode codepoint, as a string |
|[TextIsEqual](raylib.TextIsEqual) |**text1**, **text2** |Check if two text strings are equal |
|[TextLength](raylib.TextLength) |**text** |Get the length of a string in bytes (of UTF-8), not characters |
|[TextCopy](raylib.TextCopy) |**dst**, **src** |Returns src unchanged (dst is ignored, since MiniScript strings cannot be modified) |
|[LoadFontFromMemory](raylib.LoadFontFromMemory) |**fileType**, **fileData**, **fontSize**, **codepoints**=null, **codepointCount**=0 |Load a font from a RawData buffer.  fileType is the file extension, e.g. ".ttf".  codepoints is a list of ints or a string (null for the default set, 32..126); codepointCount is ignored.  Returns null on failure |
|[LoadFontData](raylib.LoadFontData) |**fileData**, **fontSize**, **codepoints**=null, **codepointCount**=0, **type**=0 |Load glyph data from TTF font data (a RawData), for use with GenImageFontAtlas or MakeFont.  codepoints is a list of ints or a string (null for 32..126); codepointCount is ignored.  type: 0 = default, 1 = bitmap, 2 = SDF.  Returns a list of glyph maps (value, offsetX, offsetY, advanceX, image); release the images with UnloadFontData |
|[UnloadFontData](raylib.UnloadFontData) |**glyphs** |Unload the glyph images in a list of glyph maps returned by LoadFontData |
|[LoadCodepoints](raylib.LoadCodepoints) |**text** |Get all codepoints in a text string, as a list of ints |
|[UnloadCodepoints](raylib.UnloadCodepoints) |**codepoints** |Does nothing (codepoint lists are freed automatically); kept for raylib compatibility |
|[LoadUTF8](raylib.LoadUTF8) |**codepoints** |Encode codepoints (a list of ints) into a UTF-8 string |
|[UnloadUTF8](raylib.UnloadUTF8) |**text** |Does nothing (strings are freed automatically); kept for raylib compatibility |
|[DrawTextCodepoints](raylib.DrawTextCodepoints) |**font**, **codepoints**, **position**=[0, 0], **fontSize**=20, **spacing**=0, **tint**=BLACK |Draw multiple characters, given as a list of int codepoints or a string |
|[GenImageFontAtlas](raylib.GenImageFontAtlas) |**glyphs**, **glyphRecs**, **fontSize**, **padding**, **packMethod** |Generate a font atlas Image from glyphs (a list of glyph maps, as from LoadFontData).  glyphRecs is a list of the same length, which is filled with each glyph's rectangle in the atlas.  packMethod: 0 = default, 1 = Skyline.  Returns null if the lists are empty or differ in length |
|[TextFormat](raylib.TextFormat) |**text**, **args**=[] |Format text, replacing each %s, %d (or %i) and %f with the next value from args, and %% with % |
|[TextFindIndex](raylib.TextFindIndex) |**text**, **search** |Find first occurrence of search within text; returns its byte index, or -1 if not found |
|[GetTextBetween](raylib.GetTextBetween) |**text**, **begin**, **end** |Get the text between the first occurrence of begin and the next end after it ("" if not found).  Result is limited to 1023 bytes |
|[TextReplace](raylib.TextReplace) |**text**, **search**, **replacement** |Replace all occurrences of search in text with replacement.  Result is limited to 1023 bytes; use TextReplaceAlloc for longer text |
|[TextReplaceAlloc](raylib.TextReplaceAlloc) |**text**, **search**, **replacement** |Replace all occurrences of search in text with replacement, with no length limit |
|[TextReplaceBetween](raylib.TextReplaceBetween) |**text**, **begin**, **end**, **replacement** |Replace the text between begin and end (keeping begin and end) with replacement; an empty or null replacement just removes it.  Result is limited to 1023 bytes; use TextReplaceBetweenAlloc for longer text |
|[TextReplaceBetweenAlloc](raylib.TextReplaceBetweenAlloc) |**text**, **begin**, **end**, **replacement** |Replace the text between begin and end (keeping begin and end) with replacement, with no length limit; an empty or null replacement just removes it |
|[TextInsert](raylib.TextInsert) |**text**, **insert**, **position** |Insert text at a byte position, moving the rest forward.  Result is limited to 1023 bytes; use TextInsertAlloc for longer text |
|[TextSubtext](raylib.TextSubtext) |**text**, **position**=0, **length**=0 |Get part of a string: length bytes from byte position (bytes of UTF-8, not characters) |
|[TextRemoveSpaces](raylib.TextRemoveSpaces) |**text** |Remove all the spaces from a string.  Result is limited to 1023 bytes |
|[TextInsertAlloc](raylib.TextInsertAlloc) |**text**, **insert**, **position** |Insert text at a byte position, moving the rest forward, with no length limit |
|[TextSplit](raylib.TextSplit) |**text**, **delimiter** |Split text at each occurrence of delimiter (its first character only) into a list of at most 128 strings; null if delimiter is empty |
|[TextJoin](raylib.TextJoin) |**textList**, **delimiter**="" |Join a list of strings with delimiter.  Result is limited to 1023 bytes |
|[TextAppend](raylib.TextAppend) |**text**, **append** |Returns text with append added to the end |
|[TextToUpper](raylib.TextToUpper) |**text** |Get upper case version of provided string.  Only basic (ASCII) letters are converted; result is limited to 1023 bytes |
|[TextToLower](raylib.TextToLower) |**text** |Get lower case version of provided string.  Only basic (ASCII) letters are converted; result is limited to 1023 bytes |
|[TextToPascal](raylib.TextToPascal) |**text** |Get PascalCase version of provided string (from snake_case).  Only basic (ASCII) characters are handled; result is limited to 1023 bytes |
|[TextToSnake](raylib.TextToSnake) |**text** |Get snake_case version of provided string.  Only basic (ASCII) characters are handled; result is limited to 1023 bytes |
|[TextToCamel](raylib.TextToCamel) |**text** |Get camelCase version of provided string (from snake_case).  Only basic (ASCII) characters are handled; result is limited to 1023 bytes |
|[TextToInteger](raylib.TextToInteger) |**text** |Get integer value from text |
|[TextToFloat](raylib.TextToFloat) |**text** |Get float value from text.  Only '.' is understood as decimal point |
|[LoadTextLines](raylib.LoadTextLines) |**text** |Split text into a list of lines, at each line feed |
|[UnloadTextLines](raylib.UnloadTextLines) |**lines** |Does nothing (lists are freed automatically); kept for raylib compatibility |

