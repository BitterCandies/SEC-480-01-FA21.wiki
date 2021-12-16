# 09/09/2021
* The only wall that I hit for this milestone was setting up ESXi because the drives and such still had the previous students' work on it. This was fixed by booting up into a different thing.
* Followed Milestone 1.2 Installing ESXi
* Followed Milestone 1.3 ISOs and networking
* Followed Milestone 1.4 VyOS configuration and Xubuntu-WAN VM creation
* Configured Xubuntu-WAN.

# 09/21/2021
* Worked on Milestone 2, hit another wall attempting to ssh to dc10-tao from xubuntu-wan-tao.
### Problem
* Attempting to ssh to deployer only returns with `Permission denied (publickey, password, keyboard-interactive)`.
* Using -v, -vv, or -vvv for verbose debugging tells us that there are return packets coming from dc10-tao under type 51. Type 51 is categorized as a public key authentication error of some sort.

# 09/25/2021
* This was continuously researched between the 21st and the 25th. On the 25th, myself and Devin attempted to reset the dc10-tao back to its snapshot, at which point it still did not give the desired outcome.

# 09/27/2021
* After instructions to redo the sysprep, ssh from xubuntu-wan-tao to dc10-tao was **successful**. The following methods were used to undo it:
```
Remove-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
```
Additionally, `regedit` was used to specifically flip the Shellids to `False` and also `Delete` the OpenSSH DefaultShell property.
* Restarted the machine and then re-did those commands. Namely:
```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
# a good time to complete via remote ssh
Set-Service -Name sshd -StartupType 'Automatic'
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```

# 09/29/2021
* Finished up Milestone 2. This specifically includes installing adds, dns, dhcp, and making a new domain user on dc10-tao.

# 09/30/2021
* I did Milestone 3. Main focus was downloading the VCenter ISO, booting up Xubuntu-wan-tao with that ISO as the selected CD/DVD Drive. There was a pretty straightforward process of installing and configuring it, and then simply pulling it up in a web browser on xubuntu-wan-tao.

# 10/05/2021
* Milestone 4.1 and 4.2 completed. I couldn't access //rackstation/isos for some reason for 4.3 so working on that.

# 10/06/2021
* Milestone 4.3 and 4.4 done.
* Worked through 5.1. Created tao sudo user, named the host fog-tao, set an IP for 10.0.17.5, added A and PTR records for it, configured the second disk, and installed FOG.
* Upon attempting to work through 5.2, I hit a wall because I learned that I hadn't actually made a snapshot for the ubuntu vm. Seeing as I couldn't possibly go back, I made a snapshot of its current state and attempted to continue from there, even just so I could learn the process from the video. Attempting to configure xubuntu-capture-target has been unsuccessful. The first shutdown with the quick registration and inventory worked fine, but the second boot of it continuously returned with an error, at which point it would reboot and try over and over again to no avail.

# 10/07/2021
* Had to re-work through 5.2. Instead of making a snapshot for the xubuntu-wan, I just set up a new xubuntu and followed the same instructions as milestone 1, stopping only at the snapshot. Password for tao on xubuntu2: (hell, no one)*self hint. I made the linked clone for it, xubuntu2.linked, and then the non-linked vm from that clone for the BASE file. And then a linked clone (xubuntu-capture-target) from that new BASE file. I worked all the way through the video and `all that is left is Deliverable 4 and the Journal`.

# 10/13/2021
* I've filled in the wiki configuration notes for Milestone 5.

# 10/14/2021
* Finished deliverable 4 and created the centos7-deploy vm.
* Milestone 5 finished.

# 10/19/2021
* I started writing 480-utils.ps1.

# 10/20/2021
* I finished writing 480-utils.ps1.
* I finished Milestone 6.

# 10/28/2021
* This was mostly just working on Milestone 7. Instead of simply editing 480-utils.ps1, I created draft versions of it to act as snapshots in case any of my code messed up. I also added 480-vars.ps1 to read configurable default variables and put them into 480-utils.

# 11/04/2021
* Added vm starting functionality to draft 3.

# 12/15/2021
* I've finished up adding the other functionalities, including making a draft 4. 
* I added all of the ansible stuff. 
* I kept running into strange problems with the way the command outputs worked. Sometimes when I ran 480-utils, the outputs would give what I wanted like a simple list of VM names, and sometimes the exact same, unchanged code would make the outputs give out all of the details of each vm, instead of just their names. I don't know what the problem is there, but the code works overall, it's just some of the commands in it like Get-VM that have been running into a couple of issues. No issues that overall affect anything else, but it just doesn't make it look as good.
* Finished Milestone 7 otherwise.
* I also started and completed Milestone 8.
* There were not many problems at all, only running into two major ones while creating the ubuntu files. I'll go into detail in the configuration notes.

# 12/16/2021
* Milestone 9, I'm going to attempt to automate two centos linux boxes to add MACsec from them, which is from my network privacy project.
* I will have to configure the following:
  * Ip address (17.10,17.11)
  * admin user (tao)
  * hostname (macsec-1, macsec-2)
  * gateway (10.0.17.2)
  * dns (10.0.17.2)
* [Network Privacy Project](https://github.com/BitterCandies/SEC-440-01-FA21/wiki/Network-Privacy-Project)
* For reference note, and only that which is related (not copying), Devin's sample does the following in the playbook:
  * Sets hostname
  * sets root pass
  * sets normal user
* I'll want to do more than that, of course, to set the network to something static. 
* After that, I may want to just put all of the macsec commands that I can into a file that can run the commands? And then exchange things as necessary?