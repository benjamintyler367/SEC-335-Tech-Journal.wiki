## Deliverable 1
Ping 10.0.5.2,21,22,23 by doing individual pings `ping 10.0.5.2` `ping 10.0.5.21` `ping 10.0.5.22` `ping 10.0.5.23`. Capture this on Wireshark. This is reconnaissance to see if possible targets are online. 

## Deliverable 2
Make a script to ping a range of addresses (10.0.5.2-10.0.5.50) to see if they are alive. 

This is my script:

`#!/bin/bash`

`read -p "Enter the network address (e.g., 192.168.1): " network`

`read -p "Enter the starting IP address: " start_ip`

`read -p "Enter the ending IP address: " end_ip`

`for ip in $(seq $start_ip $end_ip); do`

  `if ping -c 1 $network.$ip > /dev/null 2>&1; then`

    ` echo "$network.$ip is alive" `

  `else`

    ` echo "$network.$ip is not responding" `

  `fi`

`done`

Asks you for the network address that you will be using and when you enter it it will be assigned to the variable network. Asks you for the ip address that you will be using and when you enter it it will be assigned to the variable start_ip. Asks you for the ip address that you will be ending with and when you enter it it will be assigned to the variable end_ip. The next part is a for loop that will so the start ip to the end ip in a sequence. If the ping comes back alive it is suppressed by /dev/null and then it echos that it is working, if the ping isn't replied to it echos that there was no reply. 

## Deliverable 3

I took the script and just changed the line that has ping on it to fping. 

## Deliverable 4 

The Nmap flag -sn pings addresses but does not port scan and then it reports back if that computer is running or not. 

## Bash one liner nmap script to ping a range of addresses

`nmap -sn 10.0.5.2-50 -oG - | awk '/Up$/{print $2}' > /home/champuser/sweep3.txt`  