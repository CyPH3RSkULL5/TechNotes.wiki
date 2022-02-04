# Code

File can be found here:

https://github.com/CyPH3RSkULL5/TechNotes/tree/master/Eth%20Hack

```
#!/bin/bash

hostfile=
portfile=

function usage() {
    cat <<USAGE

    Usage: $0 [-hf file] [-pf file] [-h]

    Options:
        -hf | -hostfile:      The File of Hosts to Scan
        -pf | -portfile:      The File of ports to scan
	-h | -help:	      List Commands
USAGE
    exit 1
}

# if no arguments are provided, return usage function
if [ $# -eq 0 ]; then
    usage # run usage function
    exit 1
fi

for arg in "$@"; do
    case $arg in
    -hf | -hostfile)
	if [ $2 = "" ]; then
		echo "Incorrect Use of Flag or invalid input"
		return
	else
		hostfile=$2
        	shift # Remove parameter from `$@`
		shift # remove file after
	fi
        ;;
    -pf | -portfile)
    	if [ $2 = "" ]; then
		echo "Incorrect Use of Flag or invalid input"
		return
	else
		portfile=$2
        	shift # Remove parameter from `$@`
		shift # remove file after
	fi
        ;;
    -h | --help)
        usage # run usage function on help
        ;;
    *)
        #usage # run usage function if wrong argument provided
	#echo "Wrong Argument Provided"
        ;;
    esac
done

echo "host, port"
for host in $(cat $hostfile); do
	for port in $(cat $portfile); do
		timeout .1 bash -c "echo >/dev/tcp/$host/$port" 2>/dev/null &&
			echo "$host,$port"
	done
done

## Did this by myself so only some features are included.

```

## Common Nmap Commands

## Target Specification

| Example | Description |
| ---------------- | ----------- |
| nmap 192.168.1.1 | Scan a single IP |
| nmap 192.168.1.1 192.168.2.1 | Scan specific IPs |
| nmap 192.168.1.1-254 | Scan a range |
| nmap scanme.nmap.org | Scan a domain |
| nmap 192.168.1.0/24 | Scan using CIDR notation |

## Scan Techniques

| Flag | Example | Description |
| ----- | ---------------- | ----------- |
| -sS | nmap 192.168.1.1 -sS | TCP SYN port scan (Default) |
| -sT | nmap 192.168.1.1 -sT | TCP connect port scan (Default without root privilege) |
| -sU | nmap 192.168.1.1 -sU | UDP port scan |
| -sA | nmap 192.168.1.1 -sA | TCP ACK port scan |
| -sW | nmap 192.168.1.1 -sW | TCP Window port scan |
| -sM | nmap 192.168.1.1 -sM | TCP Maimon port scan | 

## Reflections

This lab didn't pose any issue, but I learned a lot more about bash scripting. I used a combination of for loops and if statements to implement flags and error checking into my program. This was super helpful as creating tools in the future will need to use flags and being able to quickly implement them will be helpful.
