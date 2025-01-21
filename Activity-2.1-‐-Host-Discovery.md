## Deliverable 1
Ping 10.0.5.2,21,22,23 by doing individual pings `ping 10.0.5.2` `ping 10.0.5.21` `ping 10.0.5.22` `ping 10.0.5.23`. Capture this on Wireshark. This is reconnaissance to see if possible targets are online. 

## Deliverable 2
Make a script to ping a range of addresses (10.0.5.2-10.0.5.50) to see if they are alive. 

This is my script:

`#!/bin/bash`

asks you for the network address that you will be using and when you enter it it will be assigned to the variable network

`read -p "Enter the network address (e.g., 192.168.1): " network`

asks you for the ip address that you will be using and when you enter it it will be assigned to the variable start_ip

`read -p "Enter the starting IP address: " start_ip`

asks you for the ip address that you will be ending with and when you enter it it will be assigned to the variable end_ip

`read -p "Enter the ending IP address: " end_ip`

`for ip in $(seq $start_ip $end_ip); do`
  `# Ping each IP address and check the exit status`
  `if ping -c 1 $network.$ip > /dev/null 2>&1; then`
    `echo "$network.$ip is alive"`
  `else`
    `echo "$network.$ip is not responding"`
  `fi`
`done`

