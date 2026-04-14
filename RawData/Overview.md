# RawData

The `RawData` class represents a blob of binary data.

`RawData` is a raylib-miniscript extension, not part of standard Raylib.


|Name | Parameters | Purpose |
|-----|------------|---------|
|[/RawData/len](len) | |get the size of this RawData object in bytes |
|[/RawData/resize](resize) |**bytes**=32 |resize this RawData object to the given number of bytes |
|[/RawData/byte](byte) |**offset**=0 |get unsigned byte (0-255) at the given byte offset |
|[/RawData/setByte](setByte) |**offset**=0, **value**=0 |set unsigned byte at the given byte offset |
|[/RawData/sbyte](sbyte) |**offset**=0 |get signed byte (-128 to 127) at the given byte offset |
|[/RawData/setSbyte](setSbyte) |**offset**=0, **value**=0 |set signed byte at the given byte offset |
|[/RawData/ushort](ushort) |**offset**=0 |get unsigned 16-bit integer (0-65535) at the given byte offset |
|[/RawData/setUshort](setUshort) |**offset**=0, **value**=0 |set unsigned 16-bit integer at the given byte offset |
|[/RawData/short](short) |**offset**=0 |get signed 16-bit integer (-32768 to 32767) at the given byte offset |
|[/RawData/setShort](setShort) |**offset**=0, **value**=0 |set signed 16-bit integer at the given byte offset |
|[/RawData/uint](uint) |**offset**=0 |get unsigned 32-bit integer at the given byte offset |
|[/RawData/setUint](setUint) |**offset**=0, **value**=0 |set unsigned 32-bit integer at the given byte offset |
|[/RawData/int](int) |**offset**=0 |get signed 32-bit integer at the given byte offset |
|[/RawData/setInt](setInt) |**offset**=0, **value**=0 |set signed 32-bit integer at the given byte offset |
|[/RawData/float](float) |**offset**=0 |get 32-bit float at the given byte offset |
|[/RawData/setFloat](setFloat) |**offset**=0, **value**=0 |set 32-bit float at the given byte offset |
|[/RawData/double](double) |**offset**=0 |get 64-bit double at the given byte offset |
|[/RawData/setDouble](setDouble) |**offset**=0, **value**=0 |set 64-bit double at the given byte offset |
|[/RawData/utf8](utf8) |**offset**=0, **bytes**=-1 |get UTF-8 string from the given byte offset (bytes=-1 reads to end) |
|[/RawData/setUtf8](setUtf8) |**offset**=0, **value**="" |write a UTF-8 string at the given byte offset; returns bytes written |
