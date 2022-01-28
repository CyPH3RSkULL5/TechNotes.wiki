## Goals of Recon

Acquire Network info, Systems, Applications, Security Tools. People, Partners

## Active vs. Passive Recon

Active reconnaissance includes interacting directly with the target. It is important to note that during this process, the target may record our IP address and log our activity. Requires permission if going beyond public access!

Passive reconnaissance makes use of the vast amount of information available on the web. When we are conducting passive reconnaissance, we are not interacting directly with the target and as such, the target has no way of knowing, recording, or logging our activity.

### Passive Recon Tools / Pivotably information

# Domain Registrations

This will pull the whois information for the website and grep for any text with an @. This is typically emails

`Whois [website] | grep @`

This simple command will give you an ip and should give their name server

`nslookup`

### Google Dorking

Google dorking is one of the most powerful tools. If you can search with very specific parameters you can find many things that are publicly available that shouldn't be.

[Google Dorking Cheat Sheet](https://gist.github.com/sundowndev/283efaddbcf896ab405488330d1bbc06)

[Google Hacking Cheat Sheet](https://www.exploit-db.com/google-hacking-database)

I recommend taking notes as you find critical information especially on key pivot points. Often times many of these pivot points make great key word searches when google dorking.

### Shodan

Shodan is a wonderful tool that can give some very revealing information of services, name servers, and more.

### Tools - Notable mentions

**Theharvester** - command line tool to query multiple search engines – also some DNS stuff

**Metagoofil** - Kali utility that performs also does metadata analysis of publicly accessible files

This tool can search sites for specific file types

**Netcraft** is a useful tool that provides a lot of network and website information

### Reflections

Passive Recon is very tedious and difficult to not switch to active recon. However, if you really focus and find specific pivot points you can cut out a lot of searching in later stages. After using pretty much all the tools listed in an assignment, they all have their own use cases. Metagoofill Shodan and Netcraft all provided the most information. I used more of my own OSINT tools though. This includes people searching (which shodan can do I think). In addition, the free web archive is a fantastic place to find insecure past sites. In our assignment we found an entire private directory.