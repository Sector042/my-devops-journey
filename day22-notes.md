# Day 22: IP Addresses and DNS

## What I learned
- An IP address identifies a device on a network. A private IP only works inside my local network, and a public IP is how the internet sees me.
- DNS is a system of servers that translates names (google.com) into IP addresses. Systems route traffic using IP addresses, and DNS is where they look up the address for a name.
- My Ubuntu runs in WSL, so its private address is different from my public one. My router shares one public IP between all my devices (NAT).

## Commands
- hostname -I: shows my machine's IP address
- getent hosts <name>: asks DNS for the address behind a name
- getent ahosts <name>: lists all the addresses DNS returns, IPv4 and IPv6
- ping -c 4 <name>: sends 4 test messages and shows round-trip time and packet loss
- curl -s https://ifconfig.me: shows my public IP (how the internet sees me)

## What I noticed
- ping had to ask DNS for the IP before it could send anything.
- The same name can return different IPs at different times. Big sites run many servers.
- getent and ping showed different address types for google.com: IPv6 and IPv4.
- ping runs forever unless I use -c or press Ctrl+C.

## What was hard
- Telling apart my private WSL address from my public address.
- A typo (getent ahost) gave "Unknown database". The error message showed me what was wrong.

## Safety
- I don't write my real public IP in notes that go to a public repo.
