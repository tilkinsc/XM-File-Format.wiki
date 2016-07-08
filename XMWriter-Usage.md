# XMWriter Usage

Using XMWriter is very simple. Supply the Image or Image[] container you want to write in XM format, and the destination.

This purpose is to provide the bare minimum for writing XM Files. This class can't be used unless you generate an image class from XMLoader, or you load in/grab a pixel array from somewhere. For example, generating screen pixels using Toolkit. Note: The writer writes directly at that location, without warning of overwriting.

## Usage
In order to utilize this class, you should use one of the write methods.

Currently there are:
* writeXMI
* writeXMM

writeXMI will take a destination directory and given Image container and write the XMI formatted file to the destination file.

writeXMM works just like writeXMI, but with an Image[] container instead of Image.