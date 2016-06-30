# XMI File Documentation


## Overview
XMI file stands for X-Media-Image. This file stores only RGBA data. RGB is possible, but not supported by this library. It may be supported in the future, but demands of RGB-formatted images is unheard of as of now. The byte order is big-endian. This image is 32 bit, not 24 bit. 24 bit implies that the image is RGB, not RGBA like 32 bit.

## Structure

### Header
The structure is made to be simple. The header, as of now, is 5 bytes long. The first byte is treated as a boolean by the loader. It marks whether or not there is any translucency within the alpha pixels. This is checked, in code, by _hasTransparency = bytes[0] == 1_. The next 4 bytes are two bytes pairs, which make up shorts. The first two bytes make up the width. The second two bytes make up the height.

Refer to this table for reference.

| Byte  | Data Type | Resulting Data |
|-------|-----------|----------------|
| 0     | boolean   | Transparency   |
| 1     | short     | Width          |
| 2     | short     | Width          |
| 3     | short     | Height         |
| 4     | short     | Height         |

### Body
Directly after the 5 byte header are the pixels. This file format only has RGBA values. This means 4 bytes to a pixel. There are no new lines. It is an array of bytes whose _length % 4 == 0_. This means _width * height * 4 == length_. The bytes are in the order of top-left pixel to bottom-right. None of that nasty BMP backwards stuff.

Refer to this table for reference.

| Byte | Data Type | Resulting Data |
|------|-----------|----------------|
| 0    | byte      | R              |
| 1    | byte      | G              |
| 2    | byte      | B              |
| 3    | byte      | A              |
| 4    | byte      | R              |
| 5    | byte      | G              |
| 6    | byte      | B              |
| 7    | byte      | A              |
| ..   | ..        | ..             |