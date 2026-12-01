
| Name        | Touch                   |
| ----------- | ----------------------- |
| Site        | Hack The Box            |
| Difficulty  | Easy                    |
| OS          | Windows                 |

# Enumeration

Before I scan for ports, I find that there is information below the IP: `Jenny Crawford / KS7X2M`. A name and a booking number. Currently, I have no use for it, but it might be important later on. Anyway, I scanned for any open ports and found a total of 4 open ports:

* Port 135: Microsoft Remote Procedure Call (MSRPC) is a client-server mechanism. This is so that a program can invoke a procedure exposed by another process, locally or over a network. 
* Port 3389: An RDP service that allows remote connection to the target's desktop.
* Port 5985: WinRM, remote management over HTTP(S) using SOAP and can expose WMI data and PowerShell Remoting endpoints.
* Port 8443: A website that leads to a login page.

## Port 8443 - Login page

The website caught my attention. I can gather from the login page that it's either asking for the device password (the device serial number) or staff badge. I used the web dev tools, and found that there is a script js script that explains the function of the scan badge login. 

### Scan badge

I've been trying for hours on this method but eventually gave up, thinking that the intended path would have to be through the password. 

### Finding the password

Since I don't know the password to the login page, I wondered if that password was hidden somewhere instead. Maybe it's inside a directory? I tried the robots.txt but got nothing. Since this might be in a directory, I used FFUF to look for any open ports. I ran the tool and waited for the results, which came in no time. I got two hits: login and api. I already knew what the login path looks like and what's inside, but I was interested about the api directory, so I fuzzed for any directories hidden in there using FFUF. I got multiple hits, but I was more interested in the status subdirectory because it showed as a status code 200, which means it is open for all to see. In there was the serial number that can be used as the password to login. 
