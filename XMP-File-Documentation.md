# XMP File Documentation


## Overview
XMP file stands for X-Media-Package. This file stores XM files then is compressed using a ZipOutputStream. The byte order is big-endian. There is no limit to how much data can be stored. Although, nothing bigger than Integer.MAX_VALUE can be stored per entry. That isn't, and doesn't need to be, supported. You can store any file you want, given that you follow the Integer.MAX_VALUE guideline. The XMP file itself isn't constrained by any limit.

The purpose of the file is to store compressed image data and some metadata about each file. XMP file are made to ease file transfer over data transfer pipelines. The metadata is meant to keep each file's name, as well as its size, as it is required to have to deflate and extract. The goal for the metadata of this file is to be minimalist to what video game need, which makes life a lot easier and code a lot cleaner. For example, manually creating a package file is a lot of work. This saves the creation of that algorithm, as well as the headache of managing the system. It shouldn't be difficult to store XMH files, for the XMH file will need to be smaller than Math.sqrt(Integer.MAX_VALUE) squared. This turns out to be somewhere short of _46340 * 46340_. Keep the combined dimensions smaller and you are fine. It is not recommended that you store XMH files inside of XMP. You should be using a ZipOutputStream instead. 

## Structure

### Header
The structure is made to be simple. The header, as of now, is 4 int long with a variable array of two ints. The first 3 bytes are the signature of the file. It should read, "xmp". The next 4 bytes are the number of files stored, and marks the structure of the file thereof. The variable array's length is reflected by the amount of files stored. Therefore, the first byte (amount of files) is the amount of components in the array there are. There are two, two components to an entry. The first int is the size of the file stored. The second int is the length of the file name.

Refer to this table for reference.

| Byte | Data Type | Resulting Data    |
|------|-----------|-------------------|
| 0    | byte      | X                 |
| 1    | byte      | M                 |
| 2    | byte      | P                 |
| 3    | int       | Number of Files 1 |
| 4    | int       | Number of Files 2 |
| 5    | int       | Number of Files 3 |
| 6    | int       | Number of Files 4 |
| 7    | int       | Width 1           |
| 8    | int       | Width 2           |
| 9    | int       | Width 3           |
| 10   | int       | Width 4           |
| 11   | int       | Name Length 1     |
| 12   | int       | Name Length 2     |
| 13   | int       | Name Length 3     |
| 14   | int       | Name Length 4     |
| ..   | ..        | ..                |


### Body
Directly after the array portion of the header are the file contents whose data are in pairs of two. This means the first chunk of data is one file with its pair of data, and the next chunk is another file with its pair of data, and so on. The body lacks any width variables. See XMP File Documentation header section. They are stored in the header. Although, the name of the file is stored here as the first part of the pair. Therefore, the first byte portion of this chunk is the name. This is separate from the header because this byte array variable is only for this file. Directly following this are the file contents. The reason for this setup is it reduces operations. In order to utilize this section, you need the File Size and Name Length found in the header.

Refer to this table for reference.

| Section | Data Type | Resulting Data |
|---------|-----------|----------------|
| 0       | String    | File Name      |
| 1       | N/A       | File Data      |
| ...     | ...       | ...            |