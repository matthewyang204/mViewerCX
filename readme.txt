+------------------------+
| mViewer CX Edition 4.1 |
+------------------------+


Introduction:
------------

mViewer CX Edition is an image reader to be used with
Ndless 3.1 or compatible on a TI-Nspire CX or TI-Nspire CX CAS.


Features:
--------

- browsing the whole Nspire file system
- scrolling
- zoom out/in
- setting brightness or contrast
- opening BMP images
- opening PNG images
- opening JPEG images
- TSR, letting you run mViewer from any Nspire document by typing mv() or mvl()


Basic installation: (without the TSR)
------------------
1) Send the "mviewer_cx.tns" document to your TI-Nspire (any folder is ok)
2) Launch mviewer a 1st time to complete installation

Advanced installation: (with the TSR)
---------------------
1) Send the "mviewer_cx.tns" document to the "/ndless/startup" folder on your TI-Nspire (might need to be created)
2) Reboot the Nspire by pressing reset.

Browser controls:
----------------

- change selected file/folder:
	* arrow up/down keys
	* numeric 8/2 keys
	* touchpad up/down zones (pressing the touchpad key is not required)

- validate selection (browse selected folder or open selected file):
	* enter key
	* return key
	* click key
	* arrow right key
	* numeric 5/6 keys
	* touchpad right zone (pressing the touchpad key is not required)

- browse parent folder:
	* arrow left key
	* numeric 4 key
	* touchpad left zone (pressing the touchpad key is not required)

- exit the browser and return to the OS:
	* esc key


Viewer controls:
---------------

- progressive scroll of image:
	* arrow up/down/right/left keys
	* numeric 1/2/3/4/6/7/8/9 keys

- immediate scroll of the full screen width/height:
	* numeric 5 key + arrow up/down/right/left keys
	* click key + arrow up/down/right/left keys
	* click key + numeric 1/2/3/4/6/7/8/9 keys
	* numeric 5 key + numeric 1/2/3/4/6/7/8/9 keys

- touchpad scroll:
	* drag & drop on the touchpad (without pressing the touchpad key)

- exit the viewer and return to the browser:
	* esc key

- increase contrast:
	* "+" key

- decrease contrast:
	* "-" key

- progressive zoom in:
	* "*" key
	* numeric 5 key
	* click key

- progressive zoom out:
	* "/" key

- emergency power off and back on
	* "ctrl" key


Usage:
-----

You need to send some images in any folder.

Prior to sending the images, you'll have to change
their file extension to "tns" (Nspire document).

For exemple, a "home.bmp" file can be renamed to "home.tns" or better "home.bmp.tns".
A "root.png" file can be renamed to "root.tns" or better "root.png.tns".

You may have to change some folder setting on your computer,
to make your OS fully display the file extensions.


You can then use mViewer in 3 ways:
- running mViewer, browsing for the right image and displaying it
- directly opening the wanted image from the TI-Nspire documents browser
- typing mv() in a TI-Nspire document or mvl() to directly reopen last image


Supported image formats:
-----------------------
* Type: BMP
	- RGB, indexed palette
	- 1, 2, 3, 8, 16, 24, 32-bits
	- none, RLE-compression, bitfield
	- with or without alpha transparency

* Type: PNG
	- RGB, indexed palette, grayscale
	- 1, 2, 3, 8, 16, 24-bits
	- with or without alpha transparency

* Type: JPEG
	- 8, 24-bits

All formats I've been able to generate with different image softwares have been tested successfully.
The BMP and PNG support is very complete and should open allmost all images you can find/generate.

If you get an image which is not displayed correctly, please send it to me.


Recommanded format:
------------------

For photos:

* TI-Nspire CX:
  - BMP 16-bits RGB-565 bitfield compressed
  - PNG 24-bits RGB
  - JPEG 24-bits RGB

* TI-Nspire:
  - BMP 8-bits indexed RLE compressed
  - PNG 8-bits indexed or grayscale
  - JPEG 8-bits grayscale

For documents:

* TI-Nspire CX:
  - BMP 8-bits indexed RLE compressed
  - PNG 8-bits indexed

* TI-Nspire:
  - BMP 4-bits indexed RLE compressed
  - PNG 4-bits indexed or grayscale

Although all above formats are supported, it is totally useless:
- to have more than 16-bits

Such files will be opened of course,
but you'll just be wasting memory space with partially useless data.


Licence:
-------
GPL v2.0


Authors:
-------

Xavier Andreani: main code 

with the help of:

* Levak: zoom in/out code
* JayTe: initial display code + libPNG port
* Excale: tests + TSR


Future versions:
---------------

* Support for other image/document formats:
- GIF
- PDF

Thanks:
------

- TI-Planet for data hosting and encouragements
- Omnimaga for testing and encouragements


Known bugs:
----------
- 16-bits signed int overflow for big images dimensions


Versions history:
----------------

4.1 (30/06/2013)
* added files auto sorting in builtin browser
* fixed transparent indexed PNG support

4.0 (20/05/2013)
* added a TSR in order to run mViewer from a TI-Nspire document by typing mv() or mvl() for last opened image
* added a config file to store last opened image path
* starts in last opened image folder

3.3 (31/07/2012)
* various memory optimisations

3.22 (30/07/2012)
* enabled back double buffering on CX, after conforming to hardware constraints (screen address aligned on 8 bytes)

3.21 (29/07/2012)
* disabled double buffering on CX because of a side bug (flickering screen) when changing screen address
* improved scrolling on zoomed in images
* improved touchpad reactivity, espacially on zoomed in images


3.2 (26/07/2012)
* integrate libJPEG library
* RAM required for temporary decompression data during a PNG opening has been reduced again
* added progress during JPEG and PNG opening

3.1 (16/04/2012)
* RAM required for temporary decompression data during a PNG opening has been divided by 3

3.0 (16/02/2012)
* added support for non-CX Nspire
* all screen I/O are made in 16-bits
* extended the zoom feature
* fixed support for grayscale PNG of 4-bits and below
* fixed scrollbar position
* added the emergency screen power off feature to the CX

2.0 alpha 1(26/01/2012)
* integrate libPNG library

1.0 alpha 1 (22/01/2012)
* modded for the CX

3.1 (11/12/2011):
* fixed a bug which prevented some RLE compressed BMP images to be displayed,
	when the last CR was omitted

3.0(RC2) (10/03/2010):
* fixed a bug which prevented some RLE compressed BMP images to be displayed,
	when a new fake (useless) line was created just before the end of file
* fixed a minor display bug in the browser

3.0RC1 (09/03/2010):
* added touchpad controls and alternative controls (as the touchpad has some sensibility problems)

2.1b (06/03/2010)
* changed clickpad controls to be compatible with future touchpad controls
* added icons in the browser
* removed "." and ".." folders in the browser

2.0 (06/01/2010):
* added a 32 colors mode
* added a progress during image loading
* you can now scroll of a full screen width/height
* more realistic greyscale convertion for color images, based on luminescance

1.0b3	(13/12/2010):
* fixed a bug if the 00FF escape code was found in an RLE compressed image
* fixed a lost character bug when the text console was reaching the the bottom of the screen
* fixed a bug with the browser when there was more than 2 pages of files

1.0b2	(12/12/2010):
* code for supporting uncompressed BMP which set a null data size in the header

1.0	(12/12/2010):
* initial release



Xavier Andréani
andreanx@hotmail.com