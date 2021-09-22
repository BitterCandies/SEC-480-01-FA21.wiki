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