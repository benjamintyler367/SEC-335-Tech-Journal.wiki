# Ethical Hacking Lab: TCP Connection Analysis and Port Scanning
## Overview
This lab focuses on understanding TCP connections and port scanning techniques using bash scripts, Wireshark, and NMAP. Students gain hands-on experience with essential network scanning tools and methodologies.
Key Objectives

1. Analyze TCP handshake, data transfer, and connection teardown using Wireshark
2. Develop a bash script for scanning multiple hosts and ports
3. Explore NMAP functionality and behavior

## Lab Components
1. Bash Scripting for Port Scanning

    Create a script to perform port scanning on multiple targets
    Key features:
        Read targets from a file
        Define a list of popular TCP ports
        Implement error checking and parameter validation
        Enhance output formatting (CSV output)

2. /dev/tcp Exploration

    Investigate the /dev/tcp virtual file system in Linux
    Understand its role in network communication within bash scripts

3. NMAP Scanning Techniques

    Perform and analyze various NMAP scans:
        Default NMAP scan
        Single port scan
        Host discovery limitation using the -Pn flag

4. Wireshark Analysis

    Capture and analyze network traffic throughout the lab
    Focus areas:
        TCP handshake process
        SYN scanning behavior
        Differences between root and non-root NMAP scans
        ICMP echo and timestamp requests in host discovery

## Conclusion
This lab provides practical experience with network scanning tools and techniques, enhancing understanding of TCP/IP communication and port scanning methodologies.

# Lab steps

## Deliverable 1

1. On Wireshark enter `tcp.port==80` to filter for only port 80. 
2. In your terminal enter `bash -c "echo >/dev/tcp/10.0.5.21/80"` when you do this a bunch of TCP packets should pop up in your terminal. 


## Deliverable 2
This is the script to ping addresses and ports in files. 

`#!/bin/bash`

`hostfile=`
`portfile=`

`echo "host,port"`


`for host in $(cat $hostfile); do `

        `for port in $(cat $portfile); do`

                `if timeout .5 bash -c "echo >/dev/tcp/$host/$port" 2>/dev/null;`

`then`

                        `echo "$host,$port - OPEN"`

                `else`

                        `echo "$host,$port - CLOSED"`

                `fi`

        `done`

`done`

## Further notes on nmap

`sudo nmap _ipaddr_` This will scan for open ports on an ip address.

`sudo nmap _ipaddr_ -p _port number_` This will nmap and see if a specific port on a network is open. 

`sudo nmap -pn _ipaddr_ -p _port number_` This will allow you nmap a network when it is blocking pings. By using -Pn, Nmap will attempt port scans on the target host(s) regardless of whether they respond to ping or not. 






