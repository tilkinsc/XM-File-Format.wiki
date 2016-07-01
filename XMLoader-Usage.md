# XMLoader Usage

Using XMLoader is very simple. Pick a file format that you want to load into memory. You will get a container that holds the information from the file format.

This purpose is to provide the bare minimum for loading everything the given file format has to offer. There is an exception to PNG, as only XM file data will be generated.

## Usage
In order to utilize this class, you should use one of the loadImage methods.

Currently there are:
* loadImagePNG (don't use, but for conversion of PNG to XM)
* loadImageXMI
* loadImageXMM

loadImageXMI will return an Image container from XMI to Image. See the Image class in source for the structure of the class. It holds width, height, pixels, and transparency.

loadImagePNG will do the same thing as loadImageXMI, but from a PNG to an Image.

loadImageXMM will return a Mipmap container from XMM to Mipmap. See the Mipmap class in source for the structure of the class. It holds mipmap levels, transparency, and a Image[] containing all mipmap level image data.