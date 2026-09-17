
|    Name    |  Management  |
| :--------: | :----------: |
|    Site    | Hack The Box |
|     OS     |    Linux     |
| Difficulty |     Easy     |

# Enumeration

Using my [portscanner](https://github.com/zer0day-oss/portscanner), I was able to scan for the ports and services. Ports 22, 80, 443, 1689, 4444, 42165, and 50389 were open. At this point, I used public information to find out what services use these ports and what they do. 
- Port 22 is an ssh service which is a secure shell that can be accessed remotely.
- Ports 80 and 443 are your web services and are among the most common and extensive attack surfaces. To be able to see the website the domain name needs to be resolved. Once it is, you will be introduced to a ssl cert warning, which can be ignored. 
- Port 1689 shows up on nmap as Java RMI. A service I'm not familiar with, so I had to look it up. Hacktricks has a summary on it, and it's an object-oriented RPC mechanism that lets code in one JVM invoke methods into another remote object JVM. There is a video on [YouTube](https://youtu.be/t_aw1mDNhzI?t=203) that explains this better.
- Port 4444 shows up on nmap as an LDAP service; this provides access to directory services, which clients can search, read, add, modify, and delete. 
- Port 42165 and it shows up as Java RMI.
- Port 50389 shows up as LDAP. 

## Enumerating the website

The website seems to be about providing an IT service for businesses. I used the 'view page source' to make sure I haven't overlooked anything. In there I found an html script that has a key with a file that leads to the assets/app.enc directory.

<img src="https://imgur.com/4Rd6DZl.png">

I tried using the key that was present on the page source to decode the app.enc file, but found that even the encoded file was also obfuscated. Therefore, it was just a rabbit hole I dug myself into. Anyway, a few hours into my reconnaissance, I clicked on the 'Client Login' button and was sent to a subdomain, which I needed to add the name of the subdomain to the hosts file. I tried several common user and password combinations that didn't work. This led me to look at the page source to find any clues that can help clear things up. 

<img src="https://imgur.com/QRs4dxC.png">


 