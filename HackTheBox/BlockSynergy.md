
| Name       | BlockSynergy |
| ---------- | ------------ |
| Site       | HackTheBox   |
| OS         | Linux        |
| Difficulty | Insane       |

# Enumeration

## Ports

I started off with scanning for ports with my portscanner, which revealed 2 open ports: 22 and 8080.  Port 22 is an ssh service while port 8080 is a httpd service with python. The ssh service is running on version 9.6p1 and the httpd service is running on werkzeug version 3.1.3 and python version running on 3.12.3. Werkzeug, I found, had a vulnerability where the console can be accessed, allowing for RCE. This is due to the debugger being enabled. This machine, though, doesn't have that enabled. As for the ssh and python versions, those ones seem to be safe. 

### Port 8080 - httpd service

Viewing the website on port 8080 reveals that it's a crypto-based website that has a wallet and mining function. It also states it'll add a blockchain. There are two api endpoints that the website mentions. One of them is /mining_data, which shows pending transactions and block information. The other is /submit_block. As the name implies, this is for submitting blocks. The format to submit them must be in json format. It is as follows: "`payload = {'address': your_address, 'block': your_block}`" . The site brings up that there is VIP membership, which can be obtained by having at least 10 coins in the wallet. VIP membership also has special privileges, like the ability to register nodes and access to special tools and insights. To view all endpoints I can go to /dashboard/api. 

