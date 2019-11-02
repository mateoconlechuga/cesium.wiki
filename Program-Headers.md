Program headers can be added to the start of your program to support icon and/or description displaying from within Cesium.

## Assembly Headers

The first instruction in your program should be a jump following the token bytes.
The format of the icon is shown below. You can use convpng with the `-j` option to
create the below icon, without needing to do it manually.

    jp .program_start
        db 1 ; Signifies a Cesium program
        db 16,16
        db 255,255,255,255,255,255,255,255,255,255,255,255,255,255,255,255
        db 255,255,255,255,255,255,192,192,192,192,255,255,255,255,255,255
        db 255,255,255,255,192,192,192,192,192,192,192,192,255,255,255,255
        db 255,255,255,192,192,192,192,192,192,192,192,192,192,255,255,255
        db 255,255,192,255,255,192,192,192,192,255,255,192,192,192,255,255
        db 255,255,255,255,255,255,192,192,255,255,255,255,192,192,192,255
        db 255,255,010,010,255,255,192,192,010,010,255,255,192,192,192,255
        db 255,192,010,010,255,255,192,192,010,010,255,255,192,192,192,255
        db 255,192,192,255,255,192,192,192,192,192,255,192,192,192,192,255
        db 255,192,192,192,192,192,192,192,192,192,192,192,192,192,192,255
        db 255,192,192,192,192,192,192,192,192,192,192,192,192,192,192,255
        db 255,192,192,192,192,192,192,192,192,192,192,192,192,192,192,255
        db 255,192,192,192,192,192,192,192,192,192,192,192,192,192,192,255
        db 255,192,192,255,192,192,192,255,255,192,192,192,255,192,192,255
        db 255,192,255,255,255,192,192,255,255,192,192,255,255,255,192,255
        db 255,255,255,255,255,255,255,255,255,255,255,255,255,255,255,255
        db "Program Description",0  ; string to display in Cesium
    .program_start:

## C Headers

If you use the C toolchain, you can use the makefile to control the header.
More information is available [here](https://github.com/CE-Programming/toolchain/wiki/Adding-an-icon-and-description).

## BASIC Headers

The Basic header only supports an icon. A description is not currently available.
I recommend using TIFreak's icon creator, available [here](https://www.ticalc.org/archives/files/fileinfo/460/46035.html), to avoid having to create the image manually. 
Note that '0' indicates a transparent color.

    ::DCS
    :"256 byte hex string"

## ICE Headers

ICE programs can have specialized headers too, although in the end they end up as assembly headers. The format is described [here](https://github.com/PeterTillema/ICE/wiki/Icon-and-description).
