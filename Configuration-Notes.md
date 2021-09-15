I used the login sent to me by Devin and then logged into super10.cyber.local (the # after super is different per person). The System should be Off. This appeared on the main page when I logged in.

After that, I looked up \\rackstation.cyber.local\isos\F21 in the actual files. In there will be a file that has 'VMvisor installer' in the name somewhere. 

[Image]

On the supermicro website, I went to Virtual Media > CD-ROM Image. There are a few fields to fill out.
* Share Host: rackstation
* Path to image: \isos\F21\VMware-VMvisor-Installer-201912001...etc
* User (optional): suzannah.zimmerman@cyber
* Password (optional): {Cyber.local password for suzannah.zimmerman}

[Image]

Then I mounted the image. It appeared in Device 1. Selected Save. Then I went to Remote Control and selected IKVM/HTML5. 

[Image]

This opened a separate window that contained the system. I then turned on the system via the Power Control in the new window. As soon as the system turned on, it loaded in and then I hit F11 as soon as it flashed the second screen where it offered to go into boot.

[Image]

It asked me to select the boot device and this is the only problem I had during this Milestone. The instructions lead us to select the ATEN Virtual CDROM YSOJ but using that boot device led me to a different student's configuration. So I had to select the Micron_1300 boot device. Everything is the same otherwise. It took awhile to get the installation done. 

Then it came up with the welcome ESXi 6.7.0 Installation screen. I hit Enter to continue. 

[Image]

Then I hit F11 to agree to the User License Agreement. 

[Image]

The next step was to select a disk to install or upgrade. I selected the Micron_1300 by hitting enter. 

[Image]

Then I selected Install ESXi, overwrite VMFS datastore using the Spacebar and hit Enter to continue. 

[Image]

I used US Default for the language.

[Image]

Then entered the new Root password. 

[Image]

It asked to confirm the installation and I hit F11 to do so. Once it confirmed and I rebooted, it turned on and gave me the option to go to F2 to login and set things up. This part was where I had realized I had hit the snag because it did not accept my root password despite me entering it and confirming it. The other tip-off that there was a problem was that it was already configured IP wise. Upon normal initial set up, it is configured to use DHCP. 

[Image]

So I hit F2 and logged in using root and the password. 

[Image]

Next was to configure it. I went to Configure Management Network > IPv4 Configuration. I selected Set static IPv4 address and network configuration via spacebar. Then I entered the assigned IPv4 address, subnet mask, and default gateway. 

[Image]

After IPv4 configuration was DNS configuration. Primary and alternate DNS servers were set to 192.168.4.4 and 4.5. The hostname was changed to super10. 

[Image]

I confirmed that the DNS suffix was cyber.local. 

[Image]

I used ESC to exit and confirmed the changes. 

[Image]