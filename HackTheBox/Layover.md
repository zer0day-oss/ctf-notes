
|    Name     |          Layover           |
| :---------: | :------------------------: |
|    Site     |         HackTheBox         |
| Difficulty  |           Medium           |
|     OS      |           Linux            |
| Credentials | Contractor:Contractor2026! |

# Enumeration 

I scanned for any opened ports, which are 22 and 3389.
+ port 22 is an ssh service with version number 9.6p1. That means that this shouldn't be of focus. 
+ port 3389 is Microsoft's RDP (Remote Desktop Protocol) service, which is able to be connected to via xfreerdp or remmina 