* [Milestone 2](https://github.com/BitterCandies/SEC-480-01-FA21/wiki/Configuration-Notes#milestone-2)
* [Milestone 3](https://github.com/BitterCandies/SEC-480-01-FA21/wiki/Configuration-Notes#milestone-3)
* [Milestone 4](https://github.com/BitterCandies/SEC-480-01-FA21/wiki/Configuration-Notes#milestone-4)
* [Milestone 5](https://github.com/BitterCandies/SEC-480-01-FA21/wiki/Configuration-Notes#milestone-5)
* [Milestone 6](https://github.com/BitterCandies/SEC-480-01-FA21/wiki/Configuration-Notes#milestone-6)
* [Milestone 7](https://github.com/BitterCandies/SEC-480-01-FA21/wiki/Configuration-Notes#milestone-7)
* [Milestone 8](https://github.com/BitterCandies/SEC-480-01-FA21/wiki/Configuration-Notes#milestone-8)

# Milestone 1

## SUPER-IPMI

I used the login sent to me by Devin and then logged into super10.cyber.local (the # after super is different per person). The System should be Off. This appeared on the main page when I logged in.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone1/super-ipmi10%20website.png)

After that, I looked up \\\rackstation.cyber.local\isos\F21 in the actual files. In there will be a file that has 'VMvisor installer' in the name somewhere. 

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone1/rackstation.png)

On the supermicro website, I went to Virtual Media > CD-ROM Image. There are a few fields to fill out.
* Share Host: rackstation
* Path to image: \isos\F21\VMware-VMvisor-Installer-201912001...etc
* User (optional): suzannah.zimmerman@cyber
* Password (optional): {Cyber.local password for suzannah.zimmerman}

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone1/virtualmedia.png)

Then I mounted the image. It appeared in Device 1. Selected Save. Then I went to Remote Control and selected IKVM/HTML5. 

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone1/remotecontrol.png)

This opened a separate window that contained the system. 

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone1/remotecontrol2.png)

I then turned on the system via the Power Control in the new window. As soon as the system turned on, it loaded in and then I hit F11 as soon as it flashed the second screen where it offered to go into boot.

It asked me to select the boot device and this is the only problem I had during this Milestone. The instructions lead us to select the `ATEN Virtual CDROM YSOJ` but using that boot device led me to a different student's configuration. So I had to select the `Micron_1300` boot device. Everything is the same otherwise. It took awhile to get the installation done. 

Then it came up with the welcome ESXi 6.7.0 Installation screen. I hit Enter to continue. 

Then I hit F11 to agree to the User License Agreement. 

The next step was to select a disk to install or upgrade. I selected the Micron_1300 by hitting enter. 

Then I selected Install ESXi, overwrite VMFS datastore using the Spacebar and hit Enter to continue. 

I used US Default for the language.

Then entered the new Root password. 

It asked to confirm the installation and I hit F11 to do so. Once it confirmed and I rebooted, it turned on and gave me the option to go to F2 to login and set things up. This part was where I had realized I had hit the snag because it did not accept my root password despite me entering it and confirming it. The other tip-off that there was a problem was that it was already configured IP wise. Upon normal initial set up, it is configured to use DHCP. 

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone1/remotecontrol3.png)

So I hit F2 and logged in using root and the password. 

Next was to configure it. I went to Configure Management Network > IPv4 Configuration. I selected Set static IPv4 address and network configuration via spacebar. Then I entered the assigned IPv4 address, subnet mask, and default gateway.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone1/ipv4settings.png)

After IPv4 configuration was DNS configuration. Primary and alternate DNS servers were set to 192.168.4.4 and 4.5. The hostname was changed to super10. 

I confirmed that the DNS suffix was cyber.local. 

I used ESC to exit and confirmed the changes. 

## SUPER10 WEBSITE

After that, I left the ESXi interface and web-browsed to the device I just set up (super10.cyber.local). I logged in with root/pass. 

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone1/super10%20website.png)

From the main page that appeared when I logged in, I navigated to Storage. There were 2 different datastores. I renamed datastore1 to datastore1-super10. 

I deleted the second datastore.

I added a new one.

I named it datastore2-super10. I selected use full disk and VMFS 6.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone1/newdatastore1.png)

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone1/newdatastore2.png)

I selected finish and confirmed by clicking yes.

I then selected the 2nd datastore and browsed to it. It only had a .sdd.sf file on it.

I selected Create Directory and called it 'isos'.

Then I uploaded from the \\\rackstation\isos\F21. The uploads went into the new 'isos' directory on the 2nd datastore. I pulled down vyos-rolling-latest and xubuntu.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone1/storage.png)

Once that was done, I navigated to Networking from the sidebar.

I went to the virtual switches and created a new standard virtual switch called 480-WAN and deleted the Uplink.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone1/switchlist.png)

I then created a port group called 480-WAN and added the 480-WAN virtual switch to it.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone1/480-wanportgroup.png)

## 480-FW10

Next step, I navigated to the VMs in the sidebar. I created a new virtual machine called 480-fw10. I selected ESXi 6.5, Linux, and Debian 10 (64-bit).

I stored it on the 2nd datastore.

I edited it to have 
* 1024MB of memory
* 8GB for the Hard disk
* Thin provisioned hard disk
* A 2nd Network adapter.
* Adapter 1 is on the VM Network.
* Adapter 2 is on the 480-WAN.
* CD/DVD Drive is pointed to the vyos-rolling-latest in the isos directory on the 2nd datastore.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone1/480-fw10.png)

On the new vyos, I logged in with vyos/vyos.

I entered `install image` into the command line. 

I selected all of the defaults.

I then also entered a new strong password for admin.

Immediately after finishing that, I powered off the system with `poweroff`.

In the settings of the vm, I switched the CD/DVD Drive 1 to Host device and unselected Connect at power on.

Then I took a base snapshot called 'Safe' and powered the system back on.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone1/snapshottaking.png)

I then configured [vyos](https://github.com/BitterCandies/SEC-350-SP21/wiki/VyOS) using commands from my other notes. This included adding the eth0 address (from the assigned list) and its description. I also added the eth1 address and its description.
* I added the default gateway.
* The name-servers.
* The dns forwarding listen-address and allow-from IPs.
* A nat source rule.
* The system host-name.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone1/480-fw10settings.png)

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone1/480-fw10settings2.png)

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone1/480-fw10settings3.png)

I entered `commit` and `save` to save these settings.

## XUbuntu-WAN-Tao

After I finished that, I went back to the ESXi website and created a new virtual machine called xubuntu-wan. It has ESXi 6.5, Linux, and Ubuntu (64-bit).

That was also on the 2nd datastore.

It has:

* 2 CPUs
* 3 GB of RAM
* 30 GB Hard disk with thin provisioned
* A 2nd hard disk with 16 GB and thin provisioned
* Network adapter on VM Network.
* CD/DVD Drive 1 on xubuntu file from datastore2 isos.
* Select connect at power on.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone1/xubuntu-wan-tao.png)

I booted the new vm up and selected Install Xubuntu.

* English US keyboard layout.
* Selected download updates while installing xubuntu.

This brought me to the next page to enter some information.
* Your Name: tao
* Computer's Name: xubuntu-wan-tao
* Username: tao
* password:
* confirm password:

I logged in with the user I just made and opened the terminal.

I installed git with `sudo apt install git`.

I entered `git clone https://github.com/gmcyber/480share`

```
cd /480share
chmod +x ubuntu-sealer.sh
sudo ./ubuntu-sealer.sh
sudo shutdown -h now
```

This required downloading a file, which can be found [here](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/ubuntu-sealer.sh).

I edited the settings and changed the CD/DVD Drive 1 to Host device, turned off connect at power on, and then the Network adapter to 480-WAN.

I booted up the vm again and edited the adapter connection. In IPv4 settings, I added the assigned ip, netmask 24, and the gateway.

# Milestone 2

## DC10-Tao

I followed along with the sys-prep demo. This included updating everything as much as possible and running the given sys-prep commands. 

This began by adding a new vm using the .ISO file instructed to download.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone2/dc10-tao.png)

I named it server19-gui. I selected ESXi 6.5, Windows, and then Windows 2016 (64-bit).

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone2/dc10-tao2.png)

After that, I selected datastore2.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone2/dc10-tao3.png)

And then I specified 2 CPUs, 4096MB of Memory, 1 Hard Disk with 40GB (thin provisioned), 2nd Hard Disk 40GB (also thin provisioned), Net Adapter 1 on VM Network (Connect at power on, and selected connect). CD/DVD as Datastore ISO (connect and connect at power on), which required me to select the ISO that was downloaded. Once that was completed, I booted it up. In booting it, I made sure while doing the intial configuration to select Windows Server 2019 Standard Desktop Experience. At the Administrator password screen, I hit CTRL+SHIFT+F3. The system rebooted on its own and I used powershell to `sconfig` it.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone2/usingsconfig.png)

This is all that is needed to use sconfig. Update Settings were changed to manual, and then I updated everything as much as possible.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone2/updating.png)

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone2/finishedupdates.png)

Once those were done, I installed VMWare Tools.

![vmwaretools](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone2/vmwaretools.png)

I added deployer as an administrator account.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone2/addingdeployer.png)

There were some given sysprep commands, so I installed OpenSSh.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone2/sysprepcmds.png)

I started SSH and then added the HKLM paths and edited some of the binaries.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone2/sysprepcmds2.png)

Using these given sysprep commands, I learned the hard way that they have to be exactly perfect. Then I used Disk Cleanup to make sure I was deleting everything and then ensuring there were no shadow copies.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone2/diskcleanup.png)

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone2/diskcleanupconfirmnoshadowcopies.png)

Following this, I used `wget` to grab [unattend.xml](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/unattend.xml) and put it in the C: drive. Then I closed the sysprep window and used a command to run sysprep instead. I restarted and then used `c:\Windows\System32\Sysprep\Sysprep.exe /oobe /generalize /unattend:C:\unattend.xml` in the command line as Administrator.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone2/runningsysprep.png)

This will cause the system to shutdown. I went and changed the CD/DVD Media to Host Device and then unchecked Connect at power on; I also unchecked Connect. 

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone2/changecddvdtohost.png)

I then made a Safe snapshot of the VM. After that, I turned it right back on, changed it to 480-WAN and updated the IPv4 settings.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone2/settingdc10ipv4.png)

All of this should have allowed me to SSH from xubuntu-wan-tao to dc10-tao. Eventually it did following some finnicking.

I used the following commands to install everything about the domain controller from ssh. I started off by installing adds, a forest, and dns.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone2/installingstuff.png)

Then I added a local domain user. This also included adding them to the domain admin group (command not shown in photo).

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone2/creatingdomainuser.jpg)

I configured DNS and added the records (photo has record commands).

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone2/addingdnsrecords.png)

Configured DHCP to work with ADDS and DNS. Added remote desktop capability, tested via Remmina.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone2/remmina.png)

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone2/remmina2.png)

An entire list of the commands used is down below.

A wall (described in the [Journal](https://github.com/BitterCandies/SEC-480-01-FA21/wiki/Journal)) was hit for awhile and then eventually fixed. An administrator user `deployer` was created. I used the following commands to set up things:
```
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName tao.local 
(Y) Yes
SafeModeAdministratorPassword: [REDACTED]

Install-WindowsFeature DNS -IncludeManagementTools
Add-DNSServerPrimaryZone -NetworkID 10.0.17.0/24 -ZoneFile "10.0.17.4.in-addr.arpa.dns"
Add-DNSServerForwarder -IPAddress 8.8.8.8 -PassThru
Add-DNSServerResourceRecordPTR -Name "4" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -PTRDomainName "dc10-tao.tao.local"
Add-DNSServerResourceRecordA -Name "480-fw10" -ZoneName "tao.local" -AllowUpdateAny -IPv4Address "10.0.17.2"
Add-DNSServerResourceRecordA -Name "xubuntu-wan-tao" -ZoneName "tao.local" -AllowUpdateAny -IPv4Address "10.0.17.100"
Add-DNSServerResourceRecordA -Name "vcenter" -ZoneName "tao.local" -AllowUpdateAny -IPv4Address "10.0.17.3"

Install-WindowsFeature DHCP -IncludeManagementTools
netsh dhcp add securitygroups
Add-DHCPServerv4Scope -Name "tao.local" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active
Set-DHCPServerv4OptionValue -ScopeID 10.0.17.0 -DNSDomain tao.local -DNSServer 10.0.17.4 -Router 10.0.17.2
Set-DHCPServerv4Scope -ScopeID 10.0.17.0 -LeaseDuration 1.00:00:00
Add-DHCPServerInDC -DNSName tao.local -IPAddress 10.0.17.4 # This required using the Domain Admin User

net user tao-adm.zimm.local [password] /ADD /DOMAIN
net group "Domain Admins" tao-adm.zimm.local /ADD /DOMAIN

Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

_Remmina for the demo video was installed via `sudo apt install remmina` on xubuntu-wan-tao_

# Milestone 3
## VCenter

This starts by uploading the VCSA ISO file onto Datastore 2 from rackstation. After that, I go into Xubuntu-WAN's settings and change the CD/DVD Drive to Datastore ISO file, where I selected the newly VCSA ISO. I booted it up and it actually opened the file path to the VCenter installer. This was /media/tao/VMware VCSA/vcsa-ui-installer/lin64/. In there is the basic 'installer' file. 

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone3/filepathinstaller.png)

After that, it was mostly a matter of running the installer, accepting some defaults, adding a few changes, and then configuring the datacenter and host. Stage 1 had some defaults, but here are pictures of some things that were changed:

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone3/stage1-4.png)

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone3/stage1-5.png)

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone3/stage1-7.png)

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone3/stage1-8.png)

Anytime it refers to super10.cyber.local, I instead referred to 192.168.3.20, its ip. There is likely some sort of misconfiguration that is not allowing it to dns properly. After stage 1 was stage 2, which was much shorter but here are the settings for it:

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone3/stage2-2.png)

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone3/stage2-3.png)

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone3/stage2finish.png)

After that, I opened the web browser and navigated to https://vcenter.tao.local. I logged in with the set password for the administrator account. Once logged in, I reset anything needed to green and then added a new datacenter.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone3/newdatacenter.png)

After that was added, I added a new host.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone3/addhost.png)

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone3/addhost-1.png)

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone3/addhost-2.png)

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone3/addhostfinish.png)

The not-shown steps of the stages and the host configuration were all set on the defaults (in some cases there weren't other choices anyway).

# Milestone 4
## 4.1 Active Directory as an SSO Provider

I started by opening the menu, selecting administration, and then selecting configuration.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/1.jpg)

I selected active directory domain and  then selected Join AD. In the pop-up, I entered the information and login for the domain admin on dc10 and the domain of tao.local.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/2.jpg)

In order to join the domain properly, I opened a new tab to the vcenter.tao.local:5480. That opened the Management website and I logged in with the vcenter administrator account.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/3.jpg)

In that home page, I selected Actions in the top right and then Reboot.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/4.jpg)

After the restart, I returned to the normal vcenter tab. Still under Menu > Administration > Configuration, I selected Identity Source and then Add Identity Source. In the pop-up, I specified tao.local. I hit done on that pop-up and then in the list of identity sources, I selected the newly added one (tao.local) and clicked on Set as Default.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/5.jpg)

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/6.jpg)

Under the Administration, just above Configuration is Users and Groups. Under Users and Groups > Groups > Scroll to find Administrators. Then I clicked on Add Members. I used the drop-down menu in the pop-up here to select tao.local and then searched for Domain Admins. Then I hit done.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/7.jpg)

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/8.jpg)

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/9.jpg)

This allowed me to log on to vcenter.tao.local using tao-adm.zimm.local. 

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/10.jpg)

## 4.2 Licensing vCenter and Super10

This starts on the vcenter.tao.local home page. Right clicked on vcenter.tao.local, selected Assign License and then New License. I entered the vcenter key and named it vcenter-480-fa21-tao. Then I hit OK.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/11.jpg)

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/12.jpg)

For the ESXi key, I 'opened' vcenter.tao.local into tao.local and then 192.168.3.20. Then I right clicked on 192.168.3.20 and did pretty much the same thing as the vcenter license. Assign License > New License. Entered vsphere/esxi key, named it esxi-super10. 

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/13.jpg)

## 4.3 CentOS 7 Base Image

I pulled down the CentOS 7 iso file into the /datastore2-super10/isos directory.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/14.jpg)

Created a new VM IN VCENTER.TAO.LOCAL. Not in super10.cyber.local.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/15.jpg)

I named it centos7-2009-base.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/16.jpg)

I selected ESXi 6.5 again.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/17.jpg)

Used the drop-downs to specify Linux and CentOS 7.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/18.jpg)

I made sure the first hard disk had 16GB and thin provisioning, as well as the second hard disk having 30GB and thin provisioning. I selected the network to be VM Network. Then the CD/DVD Drive was set to the Datastore ISO for CentOS 7. Clicked Connect and confirmed Connect at Power On.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/19.jpg)

Turned on the CentOS and hit enter at the first screen, selecting Test this media & install CentOS 7.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/20.jpg)

As soon as it opened the GUI for the installation, I selected Installation Destination and then the 16GB disk. Then Done.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/21.jpg)

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/22.jpg)

Back at the main screen > Software Selection. 

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/23.jpg)

Selected Infrastructure Server, then Done. Then Begin Installation.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/24.jpg)

Entered the Root password. Done.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/25.jpg)

Created a user called deployer, gave them a password, added them to administrators. Then all that was left was to wait.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/26.jpg)

Logged in with root, used nmtui to automatically connect to the internet, then updated everything via `yum update`. Cleaned the yum cache with `yum clean all`.

Used the command 'sys-unconfig'. This also caused it to shut down, but that was normal.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/27.jpg)

Edited the settings of the centos7 vm and changed the CD/DVD Drive to Client Device (or host, doesn't really matter).

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/28.jpg)

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/29.jpg)

After the edit, I took a Safe snapshot.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/30.jpg)

## 4.4 PowerShell(pwsh) and PowerCLI

In a terminal on the xubuntu-wan-480, used `sudo snap install powershell --classic`.

Used `pwsh` to enter into powershell.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/31.jpg)

In powershell, used `Install-Module VMware.PowerCLI -Scope CurrentUser`. Selected `Y`. Checked this with `Get-Module VMware.PowerCLI -ListAvailable`.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/32.jpg)

After that, used `Set-PowerCLIConfiguration -InvalidCertificateAction Ignore`.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/33.jpg)

Then I used `Connect-VIServer -Server vcenter.tao.local`.

I was able to login to the credentials with tao-adm.zimm.local and the password.

With that set, I was able to use `Get-VM` to check the list of VMs.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/34.jpg)

On the vcenter.tao.local, I created a new VM and Template folder called BASE-VMs.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/35.jpg)

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/36.jpg)

Back on the xubuntu-wan-tao terminal with powershell. Created the variable $base_vm using `Get-VM -Name centos7-2009-base`.

Created the variable $snapshot using `Get-Snapshot -VM $base_vm -Name "Safe"`.

Created the variable $vmhost using `Get-VMHost -Name 192.168.3.20`.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/37.jpg)

Created the variable $dstore using `Get-DataStore datastore2-super10`.

Created the variable $newvm using `New-VM -Name "fog" -VM $base_vm -LinkedClone -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $dstore`.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/38.jpg)

Now 'fog' is a new VM. I changed the Network Adapter to 480-WAN via `$newvm | Get-NetworkAdapter | Set-NetworkAdapter -NetworkName 480-WAN -Confirm:$false`.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/39.jpg)

Once it was connected, I used `$newvm | Start-VM` to start the fog VM.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone4/40.jpg)

# Milestone 5

## 5.1 Installing FOG

Since I left off having created fog-tao, I booted it up here and created a tao admin account on it. I changed the name to fog-tao, gave it the static IP for 17.5, and added the A and PTR records for my server. The important part is what happened after that. As root, I used `fdisk -l` to list all of the disks. It showed me that I did properly set up the second disk.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/1.jpg)

I used `fdisk /dev/sdb` to select the second disk. I selected `n` and then `p` for primary. Then the defaults until it came up with `Command (m for help):` again.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/2.jpg)

I hit `w` on that second `Command` prompt. This wrote the partition named `/dev/sdb1`. `fdisk -l` showed `/dev/sdb1/`.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/3.jpg)

In the normal command line, I then used `mkfs.ext4 /dev/sdb1`. This formatted the sdb1 partition. The next part is to mount this partition to a specific directory. Under the root home page, I did `mkdir /images` to create the directory I needed to connect it to. After that, I used `vi /etc/fstab`. At the very bottom of the file, I added a line for /dev/sdb1 to make sure it would always mount to the images directory.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/4.jpg)

After writing that file, I put in `mount -a`. Using `ls -l` on the /images directory showed that there's 'lost+found' now.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/5.jpg)

I installed git and then cloned the FOG project Github link. `git clone https://github.com/FOGProject/fogproject.git`

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/6.jpg)

Before running the files in fogproject, I made sure that the permissions for the images directory was the following, and that the following was added permanently to the firewall:

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/8.jpg)

I went into the new fogproject git directory and then the bin `cd fogproject/bin/`. Then I ran the installfog.sh file. `sudo ./installfog.sh`. It included configuring the following settings via Y/N:

* Yes disable SELinux
* No disable firewall
* Redhat Distro
* Normal Type Installation
* No router address DHCP Server
* No DNS
* No DHCP
* No language packs
* Yes HTTPS
* No change hostname

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/7.jpg)

It then asked to continue, that was a Yes. It took awhile to do this. It eventually asked to set a database root password. Once it was done with that, it gave me a link to go to via HTTPS. Using a different window/vm I went to the link and did not touch the fog vm. I followed it to this page:

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/9.jpg)

Once it was done installing/setting up, I went back to the fog vm and hit 'enter' to continue. It took awhile to do this too. Once it finished, it gave me default information. I was able to login to the main page with it.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/10.jpg)

Under User Management > List All Users > fog, I went to Change password to do that.

## 5.2 Image Capture

I started off here by going to dc10-tao, in the Server Manager > DHCP > dc10-tao.tao.local > IPv4 > Scope > Scope Options. I added 066 and 067 to the options.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/11.jpg) 

The next part takes the base snapshot of xubuntu-wan-tao, but I hadn't actually taken that snapshot so I just made a new, duplicate xubuntu vm called xubuntu2, which I set up identically to xubuntu-wan-tao (up to the point that I took a snapshot).

I then created a linked clone with xubuntu2, and then a base vm called 'xubuntu-20.04-base' using the linked clone. I created a snapshot of that base vm and then deleted the linked clone.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/12.jpg)

After deleting the linked clone (xubuntu2.linked), I created a new linked clone vm called xubuntu-capture-target using the base vm and the base vm's new safe snapshot.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/13.jpg)

On the fog website, I made my way to Image Management > Create New Image. 

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/14.jpg)

I created one named 'xubuntu-20.04'. I selected:

* Default Storage Group
* Linux Operating System
* xubuntu-20.04 Image Path (under /images/, remember that directory?).
* Multiple Partition Image - Single Disk (Not Resizable)

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/16.jpg)

The rest is default, so I selected 'add'. Under List All Images, xubuntu-20.04 showed up. The next part is registering the xubuntu-capture-target. This took me about 10 tries, maybe more, but eventually I got it. I went into the VM settings and the options and changed it to force into BIOS on boot up. 

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/22.jpg)

Then in the boot up utility, I went to Boot by hitting right-arrow 3 times. Then I scrolled down to Network boot from VMware VMXNET3 by hitting down-arrow 3 times. Then I moved that up to the top to prioritize that setting by hitting the plus/equals button 3 times. Then I hit F10 and confirmed.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/17.jpg)

Throughout this process it will eventually reach the following page:

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/18.jpg)

I selected Quick Registration and Inventory. This is where the timing got very very specific. Too early or too late will meant it won't work, it had a tiny window of time. It scrolled through Information (Motherboard Information, CPU Information, etc). As soon as it finished that, I shut it down manually. I had to do this by having the shut down prepared in a separate window right next to the window that had the vm up. I could check whether it actually worked by going to hosts on the fog website.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/19.jpg)

The little green symbol is supposed to be the windows logo because it mis-identified what OS it was. I clicked the yellow button next to the green and blue buttons. This button meant that I was copying the disk of capture-target to the /images/ directory of the fog vm. This opened a new page.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/20.jpg)

I picked the xubuntu-20.04 image and updated it. Under Task Management, I went to List All Hosts, clicked the yellow button again, and then went back to Active Tasks where it listed it as an Active Task.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/21.jpg)

(This is before I hit the yellow button again, just showing what it looked like)

After that, I went back to xubuntu-capture-target's settings and changed the VM Option > Boot Options back to Force boot up into BIOS. I once again hit F10 to boot it up. The screen went through a process like so:

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/24.jpg)

Once it finished, I checked the Image Management and the xubuntu-20.04 image where it showed that 30.00GB was on the client. That was proof that it worked.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/25.jpg)

I then created a new VM called xubuntu-deploy. 

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/26.jpg)

Then ESXi 6.5 and later.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/27.jpg)

The following settings, Hard Disk Thin Provisioned:

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/28.jpg)

Also selected Force Boot to BIOS again. then I started up xubuntu-deploy. I moved Network boot back up to the top and then once I got to the following page, I selected Deploy Image.

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/29.jpg)

I logged in with the fog credentials and then selected the xubuntu-20.04 image. Then I made sure it was working by taking this screenshot of the boot up process:

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/30.jpg)

**Deliverable 4 Pics**

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/31.jpg)

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/32.jpg)

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/33.jpg)

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/34.jpg)

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/35.jpg)

![](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/milestone5/36.jpg)

# Milestone 6

This milestone was pretty straightforward. I wrote this file out:
[480-utils.ps1](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/480-utils.ps1)

I used the following sources to help me, but most of it I had figured out:
* [How to Install Visual Studio Code on Ubuntu 20.04](https://linuxize.com/post/how-to-install-visual-studio-code-on-ubuntu-20-04/)
* [Working with GitHub in VS Code](https://code.visualstudio.com/docs/editor/github) 

If I looked up anything, it was miniscule, like how to color the text for Write-Host (the answer is by adding `-fore {color}` to the end. 

# Milestone 7

I used the following sources to continue the file I had previously created:

[importing variables into a ps1](https://stackoverflow.com/questions/13015953/import-variables-from-text-file-in-powershell) 

[global variables](https://techgenix.com/powershell-global-variable/)

[switches](https://docs.microsoft.com/en-us/powershell/scripting/learn/deep-dives/everything-about-switch?view=powershell-7.1)

[break loops](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_break?view=powershell-7.1#:~:text=in%20a%20script.-,Using%20break%20in%20loops,or%20while%20%2C%20in%20a%20script.)

[set network adapter](https://vdc-repo.vmware.com/vmwb-repository/dcr-public/cd82421a-ee01-40a9-97c3-424ae49db692/972fed92-0e32-4993-9d35-0557c829bebd/doc/Set-NetworkAdapter.html)

[vm network adapter changing](https://www.youtube.com/watch?v=6cofDjS7m6A)

[loop a range](https://stackoverflow.com/questions/50849416/powershell-loop-range-with-steps/50849553)

[getting from folder structure](https://communities.vmware.com/t5/VMware-PowerCLI-Discussions/Use-Get-Folder-to-get-a-count-of-all-VMs-in-folder-structure/td-p/293918)

[add port groups and virtual switches](https://www.virtuallyshane.com/posts/powercli-to-add-port-groups-to-standard-virtual-switches)

# Milestone 8

I added the static route 10.0.5.0/24 to 480-fw10 and  then used the vyos_config module for the DHCP services on blue10-lan. This meant setting NetAdapter1 on blue10-fw to 480-WAN and NetAdapter2 to blue10-lan. Instead of using [vyos1.txt](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/ansible/others/vyos1.txt), I used [vyos2.yaml](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/ansible/milestone8-1/vyos2.yaml). I additionally used [vyos-blue.yml](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/ansible/milestone8-1/vyos-blue.yml) to configure the vyos dhcp on blue10-fw. 

`ansible-playbook -i blue10-fw/vyos2.yaml --ask-pass vyos-blue.yml`

Yes, I was too lazy to change the blue10-fw directory to inventories. Anyway, after that, within the conf console on blue10-fw, I used `show service dhcp-server` to show that it had indeed been added by the ansible playbook.

On to 8.2, I created the 3 linked clones, centos-1, centos-2, and centos-3 to the blue10-lan network. I started them up and then they automatically picked up dhcp leases from blue10-fw. I could check this by using `show dhcp server leases` out-of-conf on blue10-fw. 

I pretty much just copied the ansible scripts that were shown in the video, very original. Credits, of course. These scripts included [linux.yaml](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/ansible/centos/linux.yaml), [centos-playbook.yml](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/ansible/centos/centos-playbook.yml), and [ifcfg.j2](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/ansible/centos/ifcfg.j2). The linux.yaml was specifically for creating variables to pass to the centos-playbook.yml and the ifcfg.j2. the centos-playbook.yml was the main playbook, and then the ifcfg.j2 was the network configuration centos-specific file to pass into /etc/sysconfig/network-scripts/. 

The main points of the centos-playbook.yml were to:
* set the hostname
* add 480 to /etc/sudoers.d
* add ifcfg.j2 to its respective directory
* change the network interfaces
* pass the public key for tao@xubuntu-wan into the .ssh directories of all of the centos deployer users.

I don't recall running into any problems doing any of this. The only problems may have been small ones, like missing spaces or mis-typed words in the yaml's.

For 8.3, I downloaded the ubuntu live server iso from rackstation2.cyber.local:5000 and then uploaded it into the super10 datastore2. Then I created a base vm. I made sure it was thin provisioned as always and set the datahost or whatever to the ISO file. Then I turned it on and set it to as many default as I could, besides making the sudo user and setting the hostname. After finishing the initial setup, I took off the ISO file and disconnected it, and then it could reboot and I could actually get into it. I followed the [script](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/ubuntu-server-sealer.sh) (although I didn't think setting the hostname was necessary since it was already set). After all of that, I made sure it had a Safe snapshot and then created the base image. After that, the 2 linked clones. I started the clones on blue10-lan where they could pick up 5.78 and 5.79 for dhcp ips. 

As for doing the ansible playbooks, I made copies of each respective file. [ubuntu-playbook.yml](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/ansible/ubuntu/ubuntu-playbook.yml), [ubuntu.yaml](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/ansible/ubuntu/ubuntu.yaml), and then [ubuntu-ifcfg.j2](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/ansible/ubuntu/ubuntu-ifcfg.j2). I copied everything as best I could, changing the respective settings in ubuntu.yaml. I did a first test run of the ansible playbook as usual. First, it told me that it couldn't change the network interfaces. This is because ubuntu doesn't use ifcfg.j2 files. In fact, it doesn't even have a /etc/sysconfig directory.

I looked around for the ubuntu equivalent and found that it was /etc/network/interfaces. The interfaces file was empty on ubuntu-1, but I looked up the syntax and edited ubuntu-ifcfg.j2 (but I did keep the name just so I could reference it as the network configuration). Instead of what looked more like ifcfg.j2, ubuntu-ifcfg.j2 looked very different but still referenced variables from ubuntu.yaml. I did end up editing ubuntu.yaml to add a few variables. And of course, I had to edit ubuntu-playbook.yml so that it would insert the proper file into the proper location. 

When I tried the ubuntu playbook again, it actually succeeded much to my surprise. However, the ubuntu-1 and ubuntu-2 ips didn't actually change. The file was just on there, but not being used. So I had go into ubuntu-1 and I discovered that in order for them to change, I had to restart the network service and use ifup/ifdown. But, neither of them could update or upgrade or install anything because the dns servers were messed up. So I had to 

`echo 'nameserver 8.8.8.8' | sudo tee /etc/resolv.conf > /dev/null`

The source I found said /etc/resolvconf/resolv.conf.d/base but I actually learned that it didn't exist and it was just /etc/resolv.conf. Once I did that, it fixed the dns problem so it could access us.archive.ubuntu.com or whatever. Then I ran `apt-get update && apt-get upgrade` and also `apt install network-manager ifupdown`. So finally, I did `systemctl restart network-manager` and `ifdown ens160; ifup ens160`. Despite it's insistence that ens160 was not configured, it did add the proper ips to the ens160 interfaces. But, the old ips were still on there. So I manually deleted them via `ip addr del 10.0.5.78/24 dev ens160`. 5.79 respectively. 

And finally, retrieveip (my get ip function in 480-utils) returned with the proper ip. I also still didn't set cloud.cfg or the jinja template, so I don't really know what to say about all of that. All I know is that technically the playbook worked, and technically they got the proper ips at some point.

Here are some of the sources I used during this:

[Finding ubuntu's version of /etc/sysconfig](https://www.linuxquestions.org/questions/ubuntu-63/where-is-the-file-etc-sysconfig-network-595673/)

[The regular syntax for /etc/network/interfaces, including the ifdown/ifup command](https://www.swiftstack.com/docs/install/configure_networking.html)

[Different ways to restart the network on ubuntu. I arguably didn't need this but it did refresh my mind of the possibilities](https://itsfoss.com/restart-network-ubuntu/)

[Editing the nameservers so that it connects to us.archive.ubuntu.com](https://askubuntu.com/questions/91543/apt-get-update-fails-to-fetch-files-temporary-failure-resolving-error)

[Removing ips from interfaces](https://serverfault.com/questions/486872/remove-ip-with-ip-command-in-linux)

# Milestone 10

This one was pretty straightforward. I had some trouble with ssh'ing so I had to redo the sysprep on blue10-dc on VM Network and then change back to blue10-lan to ssh from xubuntu-wan. After that, it was quite straightforward. I just copied the ansible files and did the tests as needed. vyos2.yaml was re-used, but also [dhcp-to-static.ps1.j2](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/ansible/mten/dhcp-to-static.ps1.j2) was created along with [windows-domain.yml](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/ansible/mten/windows-domain.yml), [windows-networking.yml](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/ansible/mten/windows-networking.yml), and [windows.yaml](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/ansible/mten/windows.yaml).

# Milestone 11

I created [domain-joiner.yml](https://github.com/BitterCandies/SEC-480-01-FA21/blob/main/ansible/meleven/domain-joiner.yml) in this one and the blue10-fs server, along with the two wks boxes. I did not get as far as joining the workstations to the domain. I did run into a very long problem with the domain joiner as I was quite close to completing it but it kept returning with an error

`System cannot find the file specified`

Or something along those lines. Even if there were no files referred to in the domain-joiner nor in windows.yaml. I did figure out that it was the OU=blue10 that was an issue, so I removed that and ended up getting fs01 to join.

I also had a different strange problem where vsphere was no longer detecting the ips of the new boxes, this includes dc, fs, and the two wks. I did not figure out that problem.

# [Back to the Top](https://github.com/BitterCandies/SEC-480-01-FA21/wiki/Configuration-Notes)