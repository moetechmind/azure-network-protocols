# Azure network security groups and Wireshark

I used two Azure virtual machines to see how common network protocols look in Wireshark, and how a network security group (NSG) blocks and allows traffic.

I completed this lab as part of my IT training with CourseCareers.

## Lab setup

| Machine | Purpose |
| --- | --- |
| Windows 10 (21H2) | Ran Wireshark and sent the test traffic |
| Ubuntu Server 20.04 | Received the pings and the SSH connection |

Both machines were in the same virtual network. I connected to the Windows machine with Remote Desktop.

## Blocking and allowing ping

1. Started a continuous ping from Windows to Ubuntu's private IP address and watched the requests and replies in Wireshark.
2. Changed the NSG on the Ubuntu machine to deny inbound ICMP. The pings stopped getting replies.
3. Allowed ICMP again, and the replies came back.

This is a useful pattern when troubleshooting: a failed ping doesn't always mean that a machine is down. A firewall rule may be blocking it.

## Traffic I inspected

| Protocol | How I created the traffic | What it's used for |
| --- | --- | --- |
| ICMP | `ping` to the Ubuntu machine and a public website | Testing whether a device can be reached |
| SSH | Signed in to Ubuntu and ran commands such as `ls` and `pwd` | Secure remote command line access |
| DHCP | `ipconfig /renew` | Assigning IP addresses |
| DNS | `nslookup` for google.com and disney.com | Turning names into IP addresses |
| RDP | Filtered for `tcp.port == 3389` during my remote session | Remote desktop access |

RDP traffic was constant, even when I wasn't doing anything, because my Remote Desktop session was open the whole time.

## Cleanup

I deleted the Azure resource group afterward so the lab wouldn't keep adding charges.

## Skills practiced

- Creating Windows and Linux virtual machines in Azure
- Changing NSG rules and testing the result
- Filtering traffic in Wireshark
- Using `ping`, `ipconfig`, `nslookup` and SSH
