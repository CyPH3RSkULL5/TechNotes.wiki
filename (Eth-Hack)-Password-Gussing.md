## Password Guessing

Password Guessing is achieved by creating wordlists and Dictionaries based on key words from the user. This password list could also be from popular password breaches in the past testing the most common passwords. This works more often than you would think. These tools work by testing combinations of usernames and passwords with different variations made to each.

### Pulling data from a site - CEWL

The Custom Wordlist Generator (CEWL) comes included in Kali and crawls websites and creates custom wordlists based on the words it finds.

```bash

--help, -h

sudo cewl  -d 1 <site> -w wordlist.txt

cat wordlist.txt

```

### Mangling the wordlist - rsmangler

rsmangler is a tool that takes wordlists and "mangles" them by adding, leet speak, numbers, years, mix case, special characters and various other flags.

```bash

-h

rsmangler --file samwise.small.txt -x 12 -m 9  -l -s -e -i -p -u  -a --output samwise.mangled.txt

```

**Quick-Tip**

to count items in a list

```bash
wc -l <file>
```