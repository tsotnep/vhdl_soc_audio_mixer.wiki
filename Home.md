this page will be updated by Management and System Architecture

=Introduction for Next Year's students=
hi.
if everyone started inventing/discovering physics from zero, we would have gone nowhere. our race survives and advances becase we are able to document our knowledge and pass it to the next generation, so that they will start from the point we stopped and go further.
For this reason, i am documenting most of the work we did, so you will continue from the point we stopped and accomplish the main goal, and that goal is delivering something that non-abstract that reflects that we lived on this planet, we thought, we worked and achieved something, and got good grades and reputation as well.

the detailed documentation can be viewed in corresponding part of webpage, in this section i will describe how to get the project working, how it works, what are the current problems and try give you some tips.

==how to get the project working==
we start with this section first, because i want to show you the proof, that there is something working already. so we are not documenting some abstract theory.

step 1: open ubuntu where xilinx XPS is installed and downlod repository from this link: https://github.com/SoCdesign/inputboard if you have no knowledge how to use github, some small manual is already written on the given link. switch to branch: onthewayofperfection, by command: git checkout onthewayofperfection

step 2: plug 4gb sd card, into computer(make sure ubuntu will see that), if that sd card and computer were used for same purpose before, 

 1. delete files on sd card <br/>
 2. in ubuntu go in directory "inputboard" and execute command "./sbin/clean_all" to be on safe side, its recommended to execute the command written above, note, that those scripts will not work if you go into sbin folder and execute it from there - because of special purposes.

step 3: / stay / go into / the main directory "inputboard" with terminal and execute the script "./sbin/generate_all". this command might take 1 - 1.5 hours on quite good virtual machine, in the middleway it will ask you user password (in our case: pass), then to: push enter on keyboard, then to type: YES. this instructions is making sure that it is formatting right sdcard and etc. after everything is finished, unplug sd card from computer and plug it into the zedboard Zynq 7000, make sure jumpers on zedboard are in correct position. 

step 4: connecting zedboard to internet, so that on boot, it will be able to download apache and python libraries for filter coefficient calculation, for this purpose, connect ethernet cable directly to zedboard

step 5: connect board with power source and connect UART cable to computer. Turn zedboard ON, Open TERATERM in computer, (windows or whatever) specify that its SERIAL connection, choose the right port and from SETUP > SERIAL PORT - set Baud Rate to 115200. by that time zedboard is probably started already, but you can restart everything to see that Linaro file system is booting correctly. you can also use visual interface as well with connecting VGA cable.

step 5: connect audio input cable into the blue port LINE IN - on zedboard. and connect headphones or some fancy speakers into the black colored port HPH OUT, that is located next to ethernet port. then play music and have some disco.

step 6: when you finish disco party,in tera term write following: 
 killall -9 dhclient
 dhclient eth0
 apt-get update
 apt-get install apache2
 apt-get install python-scipy
 apt-get install libapache2-mod-python
 cp -r /mnt/web/www/ /var/
 cp /mnt/web/000-default.conf /etc/apache2/sites-available/
 cp /mnt/web/apache2.conf /etc/apache2/
 service apache2 restart
 ip addr
and take this ip address and write it into computer which is on same network and you will get user interface to control audio on that board from web.

step 7: now with this user interface you can: 
 1. increase volume
 2. filter audio as you want
 2. balance audio left-right
step 8: thank us.

==how it works==
scripts.. scripts everywhere, in inputboard/sbin folder you will see all the scripts that are used to do all this stuff.

when linaro loads, rc.local file is executed that writes default values in registers. this file is in /inputboard/sd_card_linaro/etc/

==current problems==
-1. multiplier is still buggy and not very efficient.

0. when we change filter coefficients, IIR filter gets unstable, to fix this we implemented easy way, on every coeff change we are reseting filter, but reset from webserver takes time to execute, so there is a noise in audio.

1. right now filters are connected in series, because we wanted to avoid hardware resource problems, and with connecting filter parts in series, they are using one multiplier. so each multiplier takes 32 clock cycles, and that clock is 50 mhz, and we have 6 filter parts, so, to process one sample of audio takes 32*6 clock cycles. and that means.. hm probably smth is wrong in my calculations, i should look at this again

2. on webserver, try choose the frequencys so that difference will be visible. webserver is written in python

3. balance unit is clipping too much voice, fix this

4. in this INPUTBOARD, we have this superIP, in theory four of this superIP-s should be inserted in MIXERBOARD, and everything that is being done on INPUTBOARD should be done on mixerboard, but, for FOUR audio inputs. that means we have four INPUTBOARDS that are just sending audio inputs to MIXERBOARD through network and MIXERBOARD is filtering, balancing, gaining audios of each audio input separately, and then mixing all of them together and outputing that. we HAVE ALREADY vhdl code for MIXER but we cant deliver data to mixerboard

==some tips==
make sure sd card is not locked, it should be like this:
//pic

make sure jumpers are correct on zedboard
//pic

make sure uart is connected in uart port
//pic

make sure audio I/O is connected in right port
//pic

=System=
System Functionality of first iteration consists of following steps/blocks:
 1. we have 4 Source (ZedBoardSource - ZBS) and 1 Mixer/server (ZedBoardMixer - ZBM)
 2.1. on each Source, we have IP that sends out 32bit data, 16bit Left 16bit Right with sampling rate XXX.
 2.2. this 32 bit data, is filtered in the same board and put into a buffer.
 2.3. buffer gives this filtered data to ARM core and it put this into a packet, then it is sent on ZBM through LAN
 3.1. ZedBoardMixer gets this data, from 4 different source boards, through 1 Ethernet port and puts them in buffers, this means switch sends this data interleaved
 3.2. ZBM mixes all-left and all-rights of all-channels and puts them into FIFO buffer, this buffer is for input output time regulation
 3.3. buffer gives this data to AUDIO CODEC and it converts this digital data to analog and sends out on output

* this diagram on right, provides the overview of the system, from start/input to end/output.
* this diagram will gets more details after first successful iteration
* on diagram, if part of system is written in color-less box, this means it is not included in current version

The Diagram Picture on the right side, might already be OLD when you see. update time: 09.04.2015
here is the Diagram, where you can add some changes, so be CAREFUL 
 https://drive.draw.io/#G0B2xvqv-h-gKld3FOV0hQTVlYUUU

[[File:SoC_Diagram_v2_1.jpg|thumb|150px|right|alt=Alt text|The System: Audio Mixer]]

=Other Specifications=
//information that everyone should know

* '1' is reset
* bit-width of AXI bus is 32 bit, bitwidth of audi is 24 (24 + 24)

=Repositories=
https://github.com/SoCdesign
Email uibokarl@gmail.com to gain access. Everyone who has access can add members.

Further instructions in the README here
https://github.com/SoCdesign/inputboard

=Input board IP layout=

https://drive.google.com/file/d/0B2xvqv-h-gKlOExfajFhMFlTQTg/view?usp=sharing

register numbers and bit numbers are wrong, screenshot of code given below is correct <br/>
[[File:Tester Unit (1).png|700px]]
<br />
Filter: <br />
slv_reg0, .. slv_reg13, slv_reg14;

PreGain: <br />
Left: slv_reg15; Right: slv_reg16

Balance: <br />
slv_reg17 <br />

register addresses on pricture up there is wrong, this is correct <br/>
[[:File:20150619120148.png]]

[[File:20150619120148.png|1400px]]

==controlling inputboard==
driver is written in a way that first two characters represent the address we want to write the data to, and after first two character its data.

Test module and other select signals use register 27.

beginners manual: <br />
PREGAIN <br />
left gain value:<br /> 
echo 0F00000500 > /proc/superip <br />
right gain value:<br />
echo 1000000500 > /proc/superip <br />
<br />

FILTERS<br />
enable ONLY LP filter:<br />
echo 1B00000011 > /proc/superip<br />
enable ONLY BP filter: <br />
echo 1B00000101 > /proc/superip<br />
enable ONLY HP filter: <br />
echo 1B00000110 > /proc/superip<br />
enable all three filters: <br />
echo 1B00000000 > /proc/superip<br />
disable all three filters: <br />
echo 1B00000111 > /proc/superip<br />
<br />

BALANCE<br />
for 50% - 50% <br />
echo 1100000011 > /proc/superip  <br /> 



From TESTER: disable: Pregain, Filter, Balance = bypass original audio: <br />
echo 1900000111 > /proc/superip<br />
TESTER - disable: Volctrl only: <br />
echo 1900000001 > /proc/superip<br />
TESTER - disable: Filter only: <br />
echo 1900000010 > /proc/superip <br />
TESTER - disable: Balance only: <br />
echo 1900000100 > /proc/superip <br />
TESTER - enable: all components: <br />
echo 1900000000 > /proc/superip<br />


RESET - filter only : <br />
echo 1800000001 > /proc/superip<br />
echo 1800000000 > /proc/superip<br />


RESET - everything: <br />
echo 1B00010000 > /proc/superip<br />
echo 1B00000000 > /proc/superip<br />

=driver remarks=
==inputboard driver==
https://github.com/SoCdesign/inputboard/blob/master/driver/superip.c
The linux drivers function on the inputboard is to fetch the distinct samples from the slv_reg28 and slv_reg29 (left and right frame respectively) registers of the "superip" hardware component over the AXI bus.
Reading out those registers is done periodically via the handler function (line 45, 52 and 53).
The driver uses double buffering. While one buffer is modified by the handler function (for approx. 1 second), the other buffer holds the data and can be read from user space.
Reading the data from user space can be done via
https://github.com/SoCdesign/inputboard/blob/master/sd_card_boot/source/source.c

==audiomixer driver==
https://github.com/SoCdesign/audiomixer/blob/master/driver/audiomixer.c
The linux drivers function on the audiomixer is to provide several interfaces (in our case proc files) to feed data to the channel components. Because we not only use one component on the AXI bus (like with the inputboard implementation) but 5 of them (channel[0-3] + globalmixer component) the driver must be able to handle all of them.
That introduces complexity because for every call the drivers function has to determine for which component it is called right now.

The moment the kernel module is inserted (insmod audiomixer.ko) the driver probe function is called (line 671 of driver) for each component in the kernel devicetree (in our case starting from line 554)
https://github.com/SoCdesign/audiomixer/blob/master/conf/devicetree.dts
that matches the device string declarations of the driver (line 800, 801 of driver).

The status of the driver is: '''not completed''', see below.

==testing==

To test its functionality, you set up two Zedboards:
Board [0] runs the inputboard design on the FPGA.
Board [1] runs the audiomixer design.

Establish a network connection between [0] and [1] (Should be done automatically on bootup via /etc/rc.local)
On [1] switch to the directory with sink.c (e.g. in /media/ZED_BOOT/sink). Compile it. Run

nc -l 5000 | ./sink

On [0] switch to the directory with source.c (e.g. in /media/ZED_BOOT/source). Compile it. Run

./source | nc 192.168.100.1 5000

Where 192.168.100.1 is the audiomixer boards IP address.
This way the inputboards audio data gets streamed to the audiomixer board.

Now you should hear at the audiomixers output a very distorted version of the signal at the inputboards input plug.

This is due to 2 reasons according to our knowledge:
* the raw data is converted to a hex string on the inputboard side, then transmitted and then converted back from hex string to byte values on the audiomixer side. This was done out of convenience (reusing the code from the tutorial) but is _bad_ design. It forces the cpu to touch and convert every frame where it could just copy it otherwise. This can become quite a lot for the number of frames we want to process (24000 or 48000/sec).
* the receive buffer of the audiomixer driver uses double buffering as well. The ./sink application has to fill a buffer in 1 second without further synchronization. After that second the receiving buffer on the drivers side gets changed no matter the state of the user space application (./sink).
It would make sense to just use and fill a large ring buffer in the audiomixer driver instead. When no new frames arrive in time for the handler function, default to zero value.

Because of the sound issues we didn't test the driver with multiple channels. The probe function and structs of the audiomixer driver support them, the other functions don't and have to be implemented accordingly.
