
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

In there, I found a few JavaScript script files and what looks like a version number of the OpenAM software, which after looking up that particular version number, I found that it is vulnerable to [CVE-2026-33439](https://nvd.nist.gov/vuln/detail/cve-2026-33439). This particular vulnerability happens due to unsafe Java deserialization of the jato.clientSession HTTP parameter. This vulnerability can lead to pre-auth remote code execution. This can be done by sending a crafted serialized Java object to any JATO ViewBean endpoint whose JSP contains <jato:form> tags. This can be found in Password Reset pages. So now that I know this, I went ahead and used FFUF to find additional directories that could lead to the Reset page. I was unsuccessful at first, but soon found an exploit on [github](https://github.com/infernosalex/CVE-2026-33439-Python-PoC) that shows where the correct path should be to find that page. 

<img src="https://imgur.com/NcwZT3M.png">

The path is <"name of url">/openam/ui/PWResetUserValidation. From here on, I used the python script I found on github to get a reverse shell. 

# Exploit into Shell

Before I used a reverse shell, I made sure to set up a listener on my machine. Once that is done, I find that I am logged as the user openam. 

<img src="https://imgur.com/1m8Ll7n.png">
## Openam to owen

From then on, I fired up [Peass-ng](https://github.com/peass-ng/PEASS-ng) so I get as much data as I can pull from this machine. Personally, to make it easier on me, I use [Penelope](https://github.com/brightio/penelope) as a shell handler as it allows the use of several modules that I mostly use on pentests. Anyway, after running the linpeas module, I found that there were credentials for a localhost database. And that besides from the openam user, there is an owen and root account. My thought process is that I needed to lateral escalation to owen then root the machine. 

<img src="https://imgur.com/2MPYD64.png">

With the credentials I gathered for the mysql database, I used it to see if there are any credentials I could gather from this machine. From then on, I saw that there was a database named glpidb that contained a glpi_users table where it contained what looked like hashes for passwords. I used [John the Ripper](https://github.com/openwall/john) to crack these hashes, and then tried the passwords against the owen account but no dice. Oh well, after some time investigating, I grew curious about the glpicrypt.key file I found in the same directory where the config_db.php file was found. After some googling, I found out that it's related to the base64 rootdn passwd I found in MariaDB! It seems that this is a file where you can store encrypted data, which most times can be sensitive information or credentials. I downloaded this [tool](https://github.com/N3rvz/GLPI-decryptor) to decrypt the data stored in they .key file, plugged it in as the password for owen. Voilá! We got the user flag!

<img src="https://imgur.com/ZRhx0g1.png">

## Owen to root

Trying sudo -l to find what privileges I am given with sudo. The output was  `(root) NOPASSWD: /usr/bin/rdiff-backup --server --restrict-path /opt/backup --restrict-mode read-only *`. What is interesting about this command is the wildcard at the end, but before I set out to try things out, I want to understand what this command does. After looking it up on [github](https://github.com/rdiff-backup/rdiff-backup), it shows that this tool is for remote and/or local differential backups. What that means is that when it makes a backup, it only backups up the differences made to the original backup, meaning that it doesn't just make a whole new backup of the file every time. I read what each flag and argument does and a few of them standout to me. Mainly the `--remote-schema` flag. Supposedly, it works as a way to add a remote location to backup from, for example an SSH connection to another computer that also has rdiff-backup; however, this can also mean I can use this locally. Why is that important? Well, what if that location was to the contents in root? And since I have sudo privileges, I can get whatever file because sudo allows me to grab any sensitive file, including the shadow file (I already tried this, and tried cracking it, but it took way too long and it still didn't find the password for root, so I gave up on getting root and just settled with getting the root flag). For this to happen, I used this command: `rdiff-backup --remote-schema 'sudo /usr/bin/rdiff-backup --server --restrict-path /opt/backup --restrict-mode read-only --restrict-path %s' backup /::/root /tmp/rootbak && cat /tmp/rootbak/root.txt`. I'll break down what this command does. 
	- `rdiff-backup --remote-schema`: this is the main command that allows me to add another command in lieu of the one I originally invoked. I think of it as an arbitrary command. 
	- `sudo /usr/bin/rdiff-backup --server --restrict-path /opt/backup --restrict-mode read-only --restrict-path %s`: the extra --restrict-path at the end is only possible because of the wildcard, and like every command in linux, last argument wins. This means that instead of backing up /opt/backup, it'll backup whatever I argument I substitute (the %s is the symbol for substitute). 
	- `backup /::/root /tmp/rootbak && cat /tmp/rootbak/root.txt`: This is the command I substituted for %s. What it does is it adds a host_info /::/filepath (backup and the path of the file) the file path in this case being the /root path and its contents. then it backs it up to /tmp/rootbak instead of /opt/backup. Finally the cat /tmp/rootbak/root.txt reads the contents of the root.txt file. 

<img src="https://imgur.com/Ww26tJr.png">

What it looks like without the substitution: `rdiff-backup --remote-schema 'sudo /usr/bin/rdiff-backup --server --restrict-path /opt/backup --restrict-mode read-only --restrict-path backup /::/root /tmp/rootbak && cat'` The reason the substitution was involved is because --restrict-path won't accept the last part. It needed to have that substitution; otherwise, it'll throw out errors. Anyway, this was an interesting lab and I enjoyed it! 




