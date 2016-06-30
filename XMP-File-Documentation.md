# XMP File Documentation


## Overview
XMP file stands for X-Media-Package. This file stores XM files then is compressed using a ZipOutputStream. The byte order is big-endian. There is no limit to how much data can be stored. Although, nothing bigger than Integer.MAX_VALUE can be stored per entry. That isn't, and doesn't need to be, supported. While it is possible, but not recommended, you can store any file you want, given that you follow the Integer.MAX_VALUE guideline. The XMP file itself isn't constrained by any limit.

The purpose of the file is to store compressed image data and some metadata about each file. XMP file are made to ease file transfer over data transfer pipelines. The metadata is meant to keep each file's name, as well as its size, as it is required to have to deflate and extract. The goal for the metadata of this file is to be minimalist to what video game need, which makes life a lot easier and code a lot cleaner. For example, manually creating a package file is a lot of work. This saves the creation of that algorithm, as well as the headache of managing the system. It shouldn't be difficult to store XMH files, for the XMH file will need to be smaller than Math.sqrt(Integer.MAX_VALUE) squared. This turns out to be somewhere short of _46340 * 46340_. Keep the combined dimensions smaller and you are fine. It is not recommended that you store XMH files inside of XMP. You should be using a ZipOutputStream instead. 

## Structure

### Header
The structure is made to be simple. The header, as of now, is 1 int long with a variable array of two ints. The first 4 bytes is the number of files stored, and marks the structure of the file thereof. The variable array's length is reflected by the amount of files stored. Therefore, the first byte (amount of files) is the amount of components in the array there are. There 2 two components to an entry. The first int is the size of the file stored. The second int is the length of the file name.

Refer to this table for reference.

| Byte  | Data Type | Resulting Data  |
|-------|-----------|-----------------|
| 0     | int       | Number of Files |
| 1     | int       | Number of Files |
| 2     | int       | Number of Files |
| 3     | int       | Number of Files |
| 4     | int       | Width           |
| 5     | int       | Width           |
| 6     | int       | Width           |
| 7     | int       | Width           |
| 8     | int       | Name Length     |
| 9     | int       | Name Length     |
| 10    | int       | Name Length     |
| 11    | int       | Name Length     |
| ..    | ..        | ..              |


### Body
Directly after the array portion of the header are the file contents which are set in chunks. This means the first chunk of data is one file, and the next chunk is another file, and so on. The body lacks any width variables. See XMP File Documentation header section. They are stored in the header. Although, the name of the file is stored here. Therefore, the first byte portion of this chunk is the name. This is separate from the header because this byte array variable is only for this file. Directly following this are the file contents. The reason for this setup is it reduces iterations/operations.

Refer to this table for reference.

| Section | Data Type | Resulting Data |
|---------|-----------|----------------|
| 0       | String    | File Name      |
| 1       | N/A       | File Data      |
| ...     | ...       | ...            |