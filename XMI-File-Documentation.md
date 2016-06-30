# XMI File Documentation


## Overview
XMI file stands for X-Media-Image. This file stores only RGBA data. RGB is possible, but not supported by this library. It may be supported in the future, but demands of RGB-formatted images is unheard of as of now. The byte order is big-endian. This image is 32 bit, not 24 bit. 24 bit implies that the image is RGB, not RGBA like 32 bit.

The purpose of the file is to store uncompressed image data and metadata about that image, which loads faster than normal data. The only cost for not having a overhead of load time is the file size. The file size issue is not present in the transfer of data. See XMP File Format for more utilization details, which remedy the transfer problem. The metadata is meant to keep it neat. In a lot of file formats, things such as data taken, previous file version compatibility, and weird pixel store formats exist. The goal for the metadata of this image is to be minimalist to what video game images need, which makes life a lot easier and code a lot cleaner. For example, checking if there is any transparency manually doesn't exist because one byte exists in the metadata to determine if there is translucency at all within the pixels. This saves iterating through the pixels _pixels % pixel-length_ times at load.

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