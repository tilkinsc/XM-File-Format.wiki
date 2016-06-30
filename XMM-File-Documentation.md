# XMM File Documentation


## Overview
XMM file stands for X-Media-Mipmap. This file stores XMI File formatted data. See body for more details on storage. See XMI File Documentation for more information on the format of stored data. The byte order is big-endian.

The purpose of this file is to store multiple XMI files and metadata to create mipmaps. see XMI File Format for more information on XMI files. The goal for the metadata of this image is to be minimalist to what video game mipmaps need, which makes life a lot easier and code a lot cleaner. For example, checking if there is any transparency manually among all images doesn't exist because one byte exists in the metadata to determine if there is translucency at all within the all pixels. This saves iterating through the pixels _images * (pixels % pixel-length)_ times at load for each image, using XMI File Format in unison. This file format also saves opening of many files and the overhead of reading all of them separately, while saving the possibility one file may be locked and the whole application crashes grossly.

## Structure

### Header
The structure is made to be simple. The header, as of now, is 2 bytes long with a variable array of two shorts. The first byte is treated as a boolean by the loader. It marks whether or not there is any translucency within the alpha pixels of any image/mipmap level stored. This is checked, in code, by _hasTransparency = bytes[0] == 1_ for each image. The next byte represents the amount of mipmap levels, or images, stored. The variable array's length is reflected by the amount of images stored. Therefore, the second byte (amount of mipmap levels, or images) is the amount of 2 short width-height pairs there are. 

Refer to this table for reference.

| Byte | Data Type | Resulting Data       |
|------|-----------|----------------------|
| 0    | boolean   | Transparency         |
| 1    | byte      | Images/Mipmap Levels |
| 2    | short     | Width                |
| 3    | short     | Width                |
| 4    | short     | Height               |
| 5    | short     | Height               |
| ...  | ...       | ...                  |

### Body
Directly after the array portion of the header are the pixels which are set in chunks. This means the first chunk of data is one image, and the next chunk is another image, and so on. See XMI File Documentation for more information on the structure of the stored images. The body lacks any width or height variables. See XMM File Documentation header section. They are stored in the header. Although, the transparency is retained. Therefore, the first byte is the transparency of body image. This is seperate from the header's transparency because this transparency variable is only for this set of pixels. Directly following this byte are the pixels.

Refer to this table for reference. Note that byte 0 of the image is repeated only once for each image. If one where to store another image (in this case of the first image having two pixels, as per the reference table), then byte 9 would be _9 byte Transparency_.

| Byte | Data Type | Resulting Data |
|------|-----------|----------------|
| 0    | byte      | Transparency   |
| 1    | byte      | R              |
| 2    | byte      | G              |
| 3    | byte      | B              |
| 4    | byte      | A              |
| 5    | byte      | R              |
| 6    | byte      | G              |
| 7    | byte      | B              |
| 8    | byte      | A              |
| ..   | ..        | ..             |