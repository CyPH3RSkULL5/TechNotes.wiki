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

[Google Hacking Cheet Sheet](https://www.exploit-db.com/google-hacking-database)

I recommend taking notes as you find critical information especially on key pivot points. Often times many of these pivot points make great key word searches when google dorking.

### Shodan

Shodan is a wonderful tool that can give some very revealing information of services, name servers, and more.

### Tools - Notible mentions

**Theharvester ** - command line tool to query multiple search engines – also some DNS stuff

**Metagoofil ** - Kali utility that performs also does metadata analysis of publicly accessible files

This tool can search sites for specific file types

**Netcraft** is a useful tool that provides a lot of network and website information