
|    Name    | MakeSense |
| :--------: | :-------: |
| Difficulty |  Medium   |
|     OS     |   Linux   |

# Enumeration

Scanning the ports, I found that 2 ports are opened: 22 and 443, which is a ssh server and 443 being the https server. This tells me that my focus should be on the website. 

## Port 443: The website

On first look, the website is an ecommerce site. They sell web solutions to companies. This isn't important, but it is good to know what the site is about to get a good idea on what it can be vulnerable to. Using Wappalyzer, I can see that the see multiple services running in this website, notably WordPress. 

|        Name        |        Type(s)        | Version |
| :----------------: | :-------------------: | :-----: |
|     Wordpress      |     CMS and Blogs     |   N/A   |
|      JsDelivr      |          CDN          |   N/A   |
|       MySQL        |       Databases       |   N/A   |
| Apache HTTP Server |      Web Servers      | 2.4.58  |
|        PHP         | Programming Languages |   N/A   |
|       Ubuntu       |   Operating Systems   |   N/A   |
|       jQuery       | Javascript Libraries  |  3.7.1  |
|   jQuery Migrate   | Javascript Libraries  |  3.4.1  |
|       Swiper       | Javascript Libraries  |   N/A   |
|    Tailwind CSS    |     UI Frameworks     |   N/A   |

Because the website uses WordPress, I use a tool known as wpscan to enumerate for WordPress for any vulnerabilities, which I find 2 of. Both are vulnerabilities associated with versions below 7.0.2 of WordPress; WordPress is running 7.0.0. Before I go ahead with confirming those vulnerabilities, I make sure to scan for directories and subdomains, just in case there isn't any more information I can scrape from this site. 
Scanning for subdomains and directories turned up unsuccessful, so I will start with testing those vulnerabilities. Again, after using the vulnerabilities, I have not found any success, so I was stumped. Then I remembered there was a contact us prompt. I wondered if it was vulnerable to XSS injections. Lo and behold it was. I did use a cookie grabber, but that didn't grab what I wanted, but now that I know it's vulnerable to XSS, I can use that for later. 
