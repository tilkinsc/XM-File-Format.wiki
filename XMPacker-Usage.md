# XMPacker Usage

Using XMPacker is very simple. Pick an XMP that you want to unpack, or supply the files to pack to an XMP.

This purpose is to provide the bare minimum for inflating and deflating XM files. It utilized the Zipper class found inside of the source. XMPacker resolves the issue for transferring large files over network that aren't inflated. Inflated files are smaller and transfer faster over internet thereof. They are to be deflated and used later, but could be used for typical storage (as a zip) anytime. It is NOT recommended that XM files be packed on the hard drive, then, on application load, unpacked and files utilized. XM Files are against being decompressed at load time - thus the shift away from PNG.

## Usage
In order to utilize this class, you should use one of the pack methods.

Currently there are:
* pack
* unpack

pack will take a directory and given files or another directory and pack it down into one, compressed XMP file.

unpack will reverse the process of pack, given the XMP File and the output directory.