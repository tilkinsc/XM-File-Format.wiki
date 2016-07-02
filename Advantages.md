# Advantages

## PNG Files

***

### File Size
PNG files were made with standard deflate and inflate compression. The XM File format also features this compression. As space on a typical computer is now 1TB+, file space isn't a problem. That is why XM File format was chosen to be uncompressed when stored on the file system. The real problem is internet speeds. Living in a world where common people have ADSL, the typical internet user will spend a couple hours downloading lots of images for the games. This is where compression steps in. PNG is an excellent file format to use. However, the overhead is you have to decompress the file. With this library, you just need to pack everything, ship the data, and unpack everything. You also get that multi-file similarity which ever further inflates the file, thus reducing size. Internet speeds are then fast as possible.

### File Structure
PNG files have a lot of bulk in them. Looking at the wiki, there are metadata that is stored by the editor, such as photoshop, that doesn't ever have a purpose. There are files marked with metadata from cameras that tell about the camera that was used to take the photo saved to PNG. There is just a lot of bulk metadata. XM File format reduces that data to the bare minimum for the application, while having the features graphical applications devs need.

### Speed
PNG files are lengthy to load, and even lengthier when you need to make checks to enable face culling. Without this file format, you are making an even lengthier time checking for translucent pixels. That is included here. This saves _pixel_size % 4_ iterations of if statements.

## BMP Files

***

### File size
Similar to PNG files, BMP files are pretty gross to load. They can come in my different compression methods that you have to manually decompress. Although, they are mostly seen compressed like PNGs. When they are not compressed, they utilize the same amount of space. The difference here is there are tons of bulk data. The bulk data I am talking about comes from ancient times, and are built off compatibility with the different version of the same file. 

### File structure
BMP files store pixels in a weird fashion that involves padding to 4 bytes calculations. BGR is a reversed format of RGB. Since XM files use a hard 4 bpp minimum limit, XM files already surpass RGB, because XM files are RGBA. You also don't have to load the file backwards with the weird format. XM files are nicely ordered.

### Speed
There is just the different in load time. BMP files use 2 headers. XM uses 1. The 2 headers are of size 40 and 14. Although, for compatibility, these are actually variable and the length stored within the headers themselves. So after loading 40 and 14 bytes in a buffer, comes the actual pixel loading. In XM you load the pixels straight into an array then be on your merry way. With BMP, you have to create a buffer of padded size and flip bytes around. Thats a deal breaker, why not just convert the file?

## DDS Files

***

### File Size
while DDS files are fantastic, they run into overhead still. In a stressful application, you send image data over the pipeline to the graphics card as fast as you can. This is compressed data. You will run into overhead of the graphics card decompressing the data as it goes. This amount can add up fast.

### File Structure
I do not have knowledge on the file structure of DDS files.

### Speed
Since XM files are not compressed, sending data over to the graphics card is raw and the gpu can do whatever it wants with it. There is vram and ram load times that have to be taken into account. In the modern day people have 4gb+ of ram with clocks as low as 1333mhz, mostly 1600mhz+. Transferring uncompressed data is not an issue and doesn't need the acceleration of the decompression.

### Quality
As partially explained in file size, loading a DDS file has an overhead of decompression. This is as far as I can tell with speed. There are issues with using DDS files though. One of which are in fact the visual appeal. It is not recommended to use DDS files when you have smooth gradients per using the lossy compression. You should be using a lossless compression method. 

## JPG

***

# TODO