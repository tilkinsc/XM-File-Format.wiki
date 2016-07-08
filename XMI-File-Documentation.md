# XMI File Documentation


## Overview
XMI file stands for X-Media-Image. This file stores only Monochrome, RGB, or RGBA data. The byte order is big-endian. The actual pixel data can be compressed, and will need some sort of decompression, if compressed.

The purpose of the file is to store basic image data and metadata about that image, which loads faster than normal data. Expect around 34% speedup for non-compressed XMI files verses inflated PNG files. See XMP File Format for more utilization details, which remedy the transfer problem over slow networks such as ADSL. The metadata is meant to be neat and organized. In a lot of file formats, things such as data taken, previous file version compatibility, and weird pixel store formats exist. The goal for the metadata of this image is to be minimalist to what video game images need, which isn't much, which makes life a lot easier and code a lot cleaner.

## Structure

### Header
The structure is made to be simple. The header, as of now, is 9 bytes long. The first 3 bytes are the file signiture. For XMI files, the first 3 bytes make up "xmi". It marks whether or not this is a XMI file. The next 4 bytes are two shorts. The first 2 bytes are width. The second 2 bytes are height. Following this are two independant bytes which represent the color model (Monochrome, RGB, RGBA) and compression method. Note, the compression method doesn't have guidelines to which number in the byte spectrum points to what. You should NOT rely on _width * height * colorModel_ for your following bytes.


Refer to this table for reference.

| Byte | Data Type | Resulting Data |
|------|-----------|----------------|
| 0    | byte      | X              |
| 1    | byte      | M              |
| 2    | byte      | I              |
| 3    | short     | Width 1        |
| 4    | short     | Width 2        |
| 5    | short     | Height 1       |
| 6    | short     | Height 2       |
| 7    | byte      | Color Model    |
| 8    | byte      | Compression    |

### Body
Directly after the header are the pixels with the length of the pixel body. Since the pixels can be compressed, there is an int before the pixel data. This int tells you how many bytes of data follow from after till the end of the file. Do not assume _width * height * colorModel_ is the length of the file's bytes. There are no intentional new lines, adding ugliness to the file. The bytes are mandatory to be in the order of top-left pixel to bottom-right, read right to left. None of that nasty BMP backwards stuff.

Refer to this table for reference.

| Byte | Data Type | Resulting Data |
|------|-----------|----------------|
| 0    | int       | Data Size 1    |
| 1    | int       | Data Size 2    |
| 2    | int       | Data Size 3    |
| 3    | int       | Data Size 4    |
| 4    | int       | R              |
| 5    | int       | G              |
| 6    | int       | B              |
| 7    | int       | A              |
| ..   | ..        | ..             |