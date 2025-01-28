# How to use xfreerdp

1. the target box needs to have remote desktop enabled

2. launch xfreerdp and enter a command in the following format `xfreerdp /u:"username" /p:"password" /v:ip_address:3389`


# Nmap examples

`sudo nmap _ipaddr_ -p _port_ -sV` This will scan a specific port and the -sV flag will expedite the process. 

`sudo nmap _ipaddr_ -p _port_ -A` The -A flag enables the OS detection (-O) Version scanning (-sV) Script scanning (-sC) Traceroute (--traceroute). 

`sudo nmap _ipaddr_ -p 1-6000` This will scan ports 1 through 6000. 

`sudo nmap _ipaddr_ -p _135,139,445,3389_ -sV` This will scan the ports 135, 139, 445 and 3389.

# Lab reflection

This weeks labs were challenging but very informative, the lession I learned is that dhcp is my enemy and when I am getting repeative errors I should take a walk or take a nap.
