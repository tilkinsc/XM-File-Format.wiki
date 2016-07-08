# XMM File Documentation


## Overview
XMM file stands for X-Media-Mipmap. This file stores XMI File formatted data. See body for more details on storage. See XMI File Documentation for more information on the format of stored data. The byte order is big-endian.

The purpose of this file is to store multiple XMI files to create mipmaps. There are other uses, such as motion picture, but that is a very crude way of doing that. It does NOT directly store the XMI file inside of it. See XMI File Format for more information on XMI files. The goal for the metadata of this image is to be minimalist to what video game mipmaps need, which makes life a lot easier and code a lot cleaner. This file format also saves opening of many files and the overhead of reading all of them separately, while saving the possibility one file may be locked and the whole application crashes grossly. The XMM file format also brings the ability to use manually generated mipmaps, and no texture atlasing/subdivision of said atlas.

## Structure

### Header
The structure is made to be simple. The header, as of now, is 6 bytes long. The first 3 bytes is the signature of the file. It should be "xmm". The next byte represents the amount of mipmap levels, or images, stored. The following two bytes are the color model (Monochrome, RGB, RGBA) and compression. See XMI File Documentation for information on the contents.

Refer to this table for reference.

| byte | data type | resulting data |
|------|-----------|----------------|
| 0    | byte      | X              |
| 1    | byte      | M              |
| 2    | byte      | M              |
| 3    | byte      | Mipmap Levels  |
| 4    | byte      | Color Model    |
| 5    | byte      | Compression    |

### Body
Directly after the header block lies the per-image data. It goes from highest quality, 0, to lowest quality, _length_. So the first level is the dictator of the color model and compression. See XMI File Documentation for more info regarding use of compression. The body block has 3 parts: Data Size, Image Size, and Image data. The data size is an int. The size is two shorts, representing width then height. Then finally the image data which spans till the end of the file. It is not to be assumed that _width * height * colorModel_ is the length of the image data. Image data can be compressed and you should respect a local order for your compression algorithms starting at 0 being NONE, 1 being inflate/deflate, or however you want.

Refer to this table for reference.

| byte | data type | resulting data |
|------|-----------|----------------|
| 0    | int       | Data Size 1    |
| 1    | int       | Data Size 2    |
| 2    | int       | Data Size 3    |
| 3    | int       | Data Size 4    |
| 4    | short     | Width 1        |
| 5    | short     | Width 2        |
| 6    | short     | Height 1       |
| 7    | short     | Height 2       |
| 8    | N/A       | Image Data     |
| ..   | ..        | ..             |