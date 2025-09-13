# Welcome to the recurBOY FAQ / TROUBLESHOOTING guide

despite my best efforts, since the recurBOY is software running on a small computer disguised as hardware, there are still plenty of ways things can go wrong. this page should outline some of the common questions / issues and how to fix them. feel free to add to this page also if you can.

## my recurBOY doesnt start / is stuck on color-gradient

<details><summary>my recurBOY doesnt start / is stuck on color-gradient</summary>

this can happen if the operating system / file system gets corrupted - the easiest way to restore your recurBOY from this is to reflash the image to the sd-card - see next entry. one of the most common reasons this happens is if the rpi computer is unplugged while in the middle of a write operation. a good way to avoid this happening is by always safely shutting down the recurBOY before removing power by holding down the PLAY/PAUSE until the screen turns white.

_i have had reports of corrupted file systems despite safe power downs - possibly related to long use of usb-camera inputs - if you think you can reproduce this happening reliability please open an issue here and i will try to fix it_

</details>

## how to reflash the recurBOY image

<details><summary>how to reflash the recurBOY image</summary>

- download the lastest image - link can be found on the [releases page](https://github.com/cyberboy666/recurBOY/releases) - be aware that it is a 1.8gb file and may take some time.
- download a program to burn the image to the sd card - i use [etcher](https://www.balena.io/etcher/) (but there are others including the [official raspberry pi imager](https://www.raspberrypi.com/software/) )
- remove the micro-sd card from recurBOY and put into your computer
- using etcher select the image file ( eg _recurboy_v2_1_1.iso.gz_ ) and the sd-card location and let it burn.
- when this is finished put card back into (unpowered) recurBOY and then reconnect the power

_NOTE: when recurBOY is booted for the first time from a new flash it will automatically reset itself shortly after loading - this is normal to expand the file-system - just wait for it to load up for the second time and your recurBOY will be ready to use_

_NOTE: the default image outputs NTSC video - if you are in a PAL region you will also need to change this - see below_

</details>

## how to change the composite video output format

<details><summary>how to change the composite video output format</summary>

as of firmware version v3.0.0 this can be configured in the settings menu (pressing left button to enter settings then pressing `enter` on `CVBS_TYPE` to select desired output) - note that after setting the CVBS mode the recurboy will need to be restarted to begin outputing this mode

<details><summary>more configurations for composite video</summary>

to access more modes you can edit the `config.txt`:

- power down recurBOY and remove the sd-card.
- put the sd card into a computer
- open up the `boot` partition that should mount when the card is inserted
- on the top level of this partition open with a text-editor the file `config.txt`
- locate in this file the line that says: `sdtv_mode` -> set this to `sdtv_mode=2` for PAL or `sdtv_mode=0` for NTSC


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
</details>

## how do i load my own videos / shaders onto the recurBOY ?

<details><summary>how do i load my own videos / shaders onto the recurBOY ?</summary>

### via a usb-drive

the easiest way to access custom content on the recurBOY is to put it onto a usb-stick and then attach the usb-stick to the recurBOY DATA-MICRO-USB port via the OTG usb cable.

- create folders in the top level of your removable drive storage called: `Videos` , `Shaders`, `Fx` 
- put your videos/shaders file into these folders
- while recurBOY is powered down plug the usb-stick into the OTG-USB-CABLE and the other end of cable into the inner micro-usb port on recurBOY (outer one is power only)
- boot up recurBOY and you should see your custom content in the list

### from `COPY_CONTENT` in settings menu

as of firmware v3.0.0 there is a script to copy all external content from USB-DRIVE to the recurboys internal storage - just select `COPY_CONTENT` in settings menu 

### via mounting the sd-card onto a linux computer

_if you do not have a linux computer you can still use this method by live-booting into a linux os using a usb-stick and then from here access the file system on the sd_

when you mount the sd-card on a linux system you should see two partitions: `boot` and `rootfs` - by opening the `rootfs` one you should find the folders where content is loaded from at `/home/pi/Videos`, `/home/pi/Shaders`, `/home/pi/Fx` - put your files in here (also you can remove the default ones that you do not want)

### via SSH

while the recurBOY is running you can also access files on the recurBOY from your computer using SSH if they are both on the same network.

if your rpi_zero has wifi you can connect it to your home wifi and use this network to ssh from your computer. 

<details><summary>how to connect your rpi to wifi</summary>

- power down recurBOY, remove the sd-card and put it into a computer
- open the `boot` partition and create a new file called: `wpa_supplicant.conf` with content:

```
country=YOUR_COUNTRY_CODE
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
    ssid="YOUR_SSID"
    psk="YOUR_PASSWORD"
    key_mgmt=WPA-PSK
}
```

_NOTE: for security reasons you should change the default password into your pi if you are connecting it to a wireless network_

</details>

if you are not on a wifi network or your pi_zero does not have wifi you can still create a wired network connection:

- with the sd-card in the recurBOY connect the DATA-MICRO-USB (middle one) to your computer using a micro-usb cable
- after the recurBOY powers on it should establish a network connection with the computer - you can test this by entering `ping raspberrypi.local` into your computers terminal (if this does not work you may need to disable firewall)
- now you can ssh into the recurBOY by running `ssh pi@raspberrypi.local` and entering `raspberry` as the password
- to copy files across a network you can use `scp` for example:

```
scp ~/Videos/a_video.mkv pi@raspberrypi.local:/home/pi/Videos/
```

_NOTE: if you are running windows you may need to install [putty](https://putty.org/) first_

_NOTE: when connecting via ssh you may get a message like "The ECDSA host key for raspberrypi.local has changed..." you will need to go into your known_hosts and delete the SSH-key related to your PI then try again_
</details>

## my recurBOY has a few lines of random pixels on side/top of the display - how do i fix this?

<details><summary>my recurBOY has a few lines of random pixels on side/top of the display - how do i fix this?</summary>

this is due to some batches of displays being slightly different from others. from firmware v3.0.0 it can be fixed in the `SETTINGS` by selecting `PIXEL_OFFSET`
</details>

## how do i use the 16pin eurorack footprint on the pcb to power recurBOY ?

<details><summary>how do i use the 16pin eurorack footprint on the pcb to power recurBOY ?</summary>

this was added as an optional extra / after-thought and is not very well documented. but you can power recurBOY through a 16pin eurorack header _IF your eurorack power supply already sends +5v_ - attach the header like this:

<details><summary>for pcb version less than 1.0.0:</summary>

![image](https://github.com/cyberboy666/recurBOY/assets/12017938/87730257-689d-49e6-9545-77b520926ba7)
 
</details>
<p>
<details><summary>for pcb version greater 1.0.0:</summary>

<img width="1097" height="707" alt="image" src="https://github.com/user-attachments/assets/055e7c72-a47c-444f-9582-954295adb181" />

</details>
</details>

## what usb-cameras are supported by the recurBOY ?

<details><summary>what usb-cameras are supported by the recurBOY ?</summary>

recurBOY can process external video by attaching a usb camera / capture card to the OTG cable before powering it up. this was originally a 'hidden' feature as i did not expect the pi_zero to be able to process video input over usb - i was pleasantly surprised with the inputs i tested however i can not test everything.

the two types of inputs that i have seen working with recurBOY are:
- [EASYCAP USB 2.0 Capture Digital Video Converter](https://www.aliexpress.com/item/1005004523843709.html)
- an old logitech webcam i found at the tip
 
feel free to update this list if you have tested more.

if you are using a lot of external video input consider upgrading your pi_zero to a pi_zero2 which should have more resources for usb-capture

</details>

## what is this extra smd ic / unlabeled footprint on the pcb?

<details><summary>what is this extra smd ic / unlabeled footprint on the pcb? </summary>

![image](https://github.com/user-attachments/assets/a6c6b06f-d659-4211-814f-7dd87e84f7ba)

this is a dual footprint for the MCP3008 analog-to-digital ic -> its meant to give you the option to source this ic in __either__ smd or dip (not both) 

this is because in some cases it is easier / cheaper to source the smd version, but also some people who are getting into diy may still prefer to source the tht version

take note of the direction of the ic indicated by the arrows on the silkscreen -> direction is reversed depending on the selection

</details>

## what is the default midi mapping for a korg nanokontrol2 and how do i update the midi map?

<details><summary>what is the default midi mapping for a korg nanokontrol2 and how do i update the midi map?</summary>

here is a layout of the default midi mapping for the controller i use:

<img width="1644" height="532" alt="image" src="https://github.com/user-attachments/assets/5e57e2cd-f913-42b2-b12f-405d0c5cac14" />

and here the default mapping:

<img width="1644" height="532" alt="nano_kontrol_mapping" src="https://github.com/user-attachments/assets/99e541dc-b28f-425b-b38b-ee5199147c2f" />

to edit the mapping you need to find the [actionMap.json](https://github.com/cyberboy666/recurBOY/blob/main/software/ofRecurBoy/bin/data/actionMap.json) file on the recurboy - this should be found in `/home/pi/openframeworks/app/myApps/ofRecurBoy/bin/data/actionMap.json` ... 

</details>