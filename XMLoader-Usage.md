# XMLoader Usage

Using XMLoader is very simple. Pick a file format that you want to load into memory. You will get a container that holds the information from the file format.

This purpose is to provide the bare minimum for loading everything the given file format has to offer. There is an exception to PNG, as only XM file-required data will be generated from it.

## Usage
In order to utilize this class, you should use one of the loadImage methods.

Currently there are:
* loadImagePNG (don't use, but for conversion of PNG to XM)
* loadImageXMI
* loadImageXMM

loadImageXMI will return an Image container from XMI File to Image. See the Image class in source for the structure of the class. It holds width, height, color model, compression flag, and image data.

loadImagePNG will do the same thing as loadImageXMI, but from a PNG to an Image. Again, not recommended for use - but very viable to load in PNG files.

loadImageXMM will return a Image[] container from XMM to Mipmap. It holds mipmap levels, with 0 being the base. It is assumed that following Image in Image[] after 0 have the same color model and compression. Although, it is never explicitly declared.