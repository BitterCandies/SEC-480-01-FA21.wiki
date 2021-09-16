I used the login sent to me by Devin and then logged into super10.cyber.local (the # after super is different per person). The System should be Off. This appeared on the main page when I logged in.

After that, I looked up \\\rackstation.cyber.local\isos\F21 in the actual files. In there will be a file that has 'VMvisor installer' in the name somewhere. 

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

After that, I left the ESXi interface and web-browsed to the device I just set up (super10.cyber.local). I logged in with root/pass. 

[Image]

From the main page that appeared when I logged in, I navigated to Storage. There were 2 different datastores. I renamed datastore1 to datastore1-super10. 

[Image]

I deleted the second datastore.

[Image]

I added a new one.

[Image]

I named it datastore2-super10. I selected use full disk and VMFS 6.

[Image]

I selected finish and confirmed by clicking yes.

[Image]

I then selected the 2nd datastore and browsed to it. It only have a .sdd.sf file on it.

[Image]

I selected Create Directory and called it 'isos'.

[Image]

Then I uploaded from the \\rackstation\isos\F21. The uploads went into the new 'isos' directory on the 2nd datastore. I pulled down vyos-rolling-latest and xubuntu.

[Image]

Once that was done, I navigated to Networking from the sidebar.

[Image]

I went to the virtual switches and created a new standard virtual switch called 480-WAN and deleted the Uplink.

[Image]

I then created a port group called 480-WAN and added the 480-WAN virtual switch to it.

[Image]

Next step, I navigated to the VMs in the sidebar. I created a new virtual machine called 480-fw10. I selected ESXi 6.5, Linux, and Debian 10 (64-bit).

[Image]

I stored it on the 2nd datastore.

[Image]

I edited it to have 
* 1024MB of memory
* 8GB for the Hard disk
* Thin provisioned hard disk
* A 2nd Network adapter.
* Adapter 1 is on the VM Network.
* Adapter 2 is on the 480-WAN.
* CD/DVD Drive is pointed to the vyos-rolling-latest in the isos directory on the 2nd datastore.

On the new vyos, I logged in with vyos/vyos.

[Image]

I entered `install image` into the command line. 

[Image]

I selected all of the defaults.

[Image]

I then also entered a new strong password for admin.

[Image]

Immediately after finishing that, I powered off the system.

[Image]

In the settings of the vm, I switched the CD/DVD Drive 1 to Host device and unselected Connect at power on.

[Image]

Then I took a base snapshot called 'Safe' and powered the system back on.

[Image]

I then configured vyos using commands from my other notes. This included adding the eth0 address (from the assigned list) and its description. I also added the eth1 address and its description.

[Image]

I added the default gateway.

[Image]

The name-servers.

[Image]

The dns forwarding listen-address and allow-from IPs.

[Image]

A nat source rule.

[Image]

The system host-name.

[Image]

I entered `commit` and `save` to save these settings.

[Image]

After I finished that, I went back to the ESXi website and created a new virtual machine called xubuntu-wan. It has ESXi 6.5, Linux, and Ubuntu (64-bit).

[Image]

That was also on the 2nd datastore.

[Image]

It has:

* 2 CPUs
* 3 GB of RAM
* 30 GB Hard disk with thin provisioned
* A 2nd hard disk with 16 GB and thin provisioned
* Network adapter on VM Network.
* CD/DVD Drive 1 on xubuntu file from datastore2 isos.
* Select connect at power on.

[Image]

I booted the new vm up and selected Install Xubuntu.

[Image]

* English US keyboard layout.
* Selected download updates while installing xubuntu.

[Image]

This brought me to the next page to enter some information.
* Your Name: tao
* Computer's Name: ubuntu
* Username: tao
* password:
* confirm password:

[Image]

I logged in with the user I just made and opened the terminal.

[Image]

I installed git with `sudo apt install git`.

[Image]

I entered `git clone https://github.com/gmcyber/480share`

[Image]

`chmod +x ubuntu-sealer.sh`

[Image]

`sudo ./ubuntu-sealer.sh`

[Image]

`sudo shutdown -h now`

[Image]

I edited the settings and changed the CD/DVD Drive 1 to Host device, turned off connect at power on, and then the Network adapter to 480-WAN. I also made a new snapshot of this vm.

[Image]

I booted up the vm again and edited the adapter connection. In IPv4 settings, I added the assigned ip, netmask 24, and the gateway.

[Image]

