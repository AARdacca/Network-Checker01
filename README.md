# Network Checker

## What It Does
This is a Bash script that automates network health checks for my lab. It pings target hosts to see if they are online and uses Netcat to check if specific TCP ports (like SSH and HTTP) are open. Finally, it saves a neatly formatted, timestamped report of all the findings.

## How to Run
1. Clone this repository:
   ```bash
   git clone [https://github.com/YOUR-USERNAME/network-checker.git](https://github.com/YOUR-USERNAME/network-checker.git)
   cd network-checker
   ```
2. Make the script executable:
   ```bash
   chmod +x network-check.sh
   ```
3. Run the script (it uses `hosts.txt` by default):
   ```bash
   ./network-check.sh
   ```

## Example Output
```text
==================================
 NETWORK CHECK REPORT
==================================
Date: Sat Dec 13 08:30:01 AM UTC 2026
Hostname: kali
User: kali

----- Connectivity Checks -----
[+] 127.0.0.1 is responding
 [+] port 22 open
 [+] port 80 open
[-] No ping response from 192.0.2.1
 [-] port 22 closed
 [-] port 80 closed

----- Summary -----
Hosts responding: 1 of 2
```

## Tests
Here are the three tests I ran to ensure the script handles different scenarios correctly:

**Test A: Normal Run**
Checking a live host with open ports.
![Normal run showing 127.0.0.1 responding and ports open](network-checker/screenshots/test-a-normal.png)

**Test B: Host Down**
Checking an unresponsive documentation IP (192.0.2.1) to verify it correctly identifies offline hosts.
![Host down test showing no ping response and closed ports](network-checker/screenshots/test-b-host-down.png)

**Test C: Missing File**
Running the script with a non-existent target file to test the error handling.
![Missing file error test](network-checker/screenshots/test-c-missing-file.png)

## Schedule
I set up a `cron` job to run this script automatically every day at 8:30 AM so I always have a fresh morning report waiting for me.

**Cron line:** 
`30 8 * * * cd $HOME/network-checker && ./network-check.sh > /dev/null 2>&1`

![Crontab output showing the scheduled job](network-checker/screenshots/cron.png)

## AI Use
AI helped me understand how to properly format the while read loop to skip comment lines in the hosts.txt file, and how to use the tee command to output to both the screen and the file at the same time.