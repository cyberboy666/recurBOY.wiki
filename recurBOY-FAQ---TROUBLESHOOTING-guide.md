# Welcome to the recurBOY FAQ / TROUBLESHOOTING guide

despite my best efforts, since the recurBOY is software running on a small computer disguised as hardware, there are still plenty of ways things can go wrong. this page should outline some of the common questions / issues and how to fix them. feel free to add to this page also if you can.

## my recurBOY doesnt start / is stuck on color-gradient

this can happen if the operating system / file system gets corrupted - the easiest way to restore your recurBOY from this is to reflash the image to the sd-card - see next entry. one of the most common reasons this happens is if the rpi computer is unplugged while in the middle of a write operation. a good way to avoid this happening is by always safely shutting down the recurBOY before removing power by holding down the PLAY/PAUSE until the screen turns white.

_i have had reports of corrupted file systems despite safe power downs - possibly related to long use of usb-camera inputs - if you think you can reproduce this happening reliability please open an issue here and i will try to fix it_

## how to reflash the recurBOY image

- download the lastest image - link can be found on the [releases page](https://github.com/cyberboy666/recurBOY/releases) - be aware that it is a 1.8gb file and may take some time.
- download a program to burn the image to the sd card - i use [etcher](https://www.balena.io/etcher/) (but there are others including the [official raspberry pi imager](https://www.raspberrypi.com/software/) )
- remove the micro-sd card from recurBOY and put into your computer
- using etcher select the image file ( eg _recurboy_v2_1_1.iso.gz_ ) and the sd-card location and let it burn.
- when this is finished put card back into (unpowered) recurBOY and then reconnect the power

_NOTE: when recurBOY is booted for the first time from a new flash it will automatically reset itself shortly after loading - this is normal to expand the file-system - just wait for it to load up for the second time and your recurBOY will be ready to use_

_NOTE: the default image outputs NTSC video - if you are in a PAL region you will also need to change this - see below_

## how to change the composite video output format

by default the recurBOY image outputs composite video in NTSC format. if you require PAL video you can change it by following these steps:

- power down recurBOY and remove the sd-card.
- put the sd card into a computer
- open up the `boot` partition that should mount when the card is inserted
- on the top level of this partition open with a text-editor the file `config.txt`
- locate in this file the line that says: `sdtv_mode` -> set this to `sdtv_mode=2` for PAL or `sdtv_mode=0` for NTSC

<details><summary>more configurations for composite video</summary>

<h2>Composite video mode options</h2>
<h3>sdtv_mode</h3>
<p>The <code>sdtv_mode</code> command defines the TV standard used for 
composite video output. On the original Raspberry Pi, composite video is
 output on the RCA socket. On other Raspberry Pi's, except for Pi Zero 
and Compute Module, composite video is output along with sound on the 4 
pole TRRS ("headphone") socket. On the Pi Zero, there is an unpopulated 
header labelled "TV" which outputs composite video. On the Compute 
Module, composite video is available via the TVDAC pin. The default 
value of <code>sdtv_mode</code> is <code>0</code>.</p>

sdtv_mode | result
-- | --
0 | Normal NTSC
1 | Japanese version of NTSC – no pedestal
2 | Normal PAL
3 | Brazilian version of PAL – 525/60 rather than 625/50, different subcarrier
16 | Progressive scan NTSC
18 | Progressive scan PAL


<h3>sdtv_disable_colourburst</h3>
<p>Setting <code>sdtv_disable_colourburst</code> to <code>1</code> disables colourburst on composite video output. The picture will be displayed in monochrome, but it may appear sharper.</p>

</details>

_NOTE: in the next software update i plan to make this switchable within the recurBOY app - see [this issue](https://github.com/cyberboy666/recurBOY/issues/28)_

## how do i load my own videos / shaders onto the recurBOY ?

### via a usb-drive

the easiest way to access custom content on the recurBOY is to put it onto a usb-stick and then attach the usb-stick to the recurBOY DATA-MICRO-USB port via the OTG usb cable.

- create folders in the top level of your removable drive storage called: `Videos` , `Shaders`, `Fx` 
- put your videos/shaders file into these folders
- while recurBOY is powered down plug the usb-stick into the OTG-USB-CABLE and the other end of cable into the inner micro-usb port on recurBOY (outer one is power only)
- boot up recurBOY and you should see your custom content in the list

### via mounting the sd-card onto a linux computer

_if you do not have a linux computer you can still use this method by live-booting into a linux os using a usb-stick and then from here access the file system on the sd_

when you mount the sd-card on a linux system you should see two partitions: `boot` and `rootfs` - by opening the `rootfs` one you should find the folders where content is loaded from at `/home/pi/Videos`, `/home/pi/Shaders`, `/home/pi/Fx` - put your files in here (also you can remove the default ones that you do not want)

### via SSH

while the recurBOY is running you can also access files on the recurBOY from your computer using SSH if they are both on the same network.

if your rpi_zero has wifi you can connect it to your home wifi and use this network to ssh from your computer. 


