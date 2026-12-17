# Pi-hole DNS server on Proxmox

I built a DNS server for my home network so I could filter unwanted requests and investigate connectivity problems from one place.

## Dashboard

![Pi-hole dashboard showing query volume and client activity](../assets/dns/dashboard.png)

During the period shown, Pi-hole received **47,820 queries from 24 active clients** and blocked **5,443 (11.4%)**. A single app can generate many lookups, so these counts measure DNS requests, not websites visited or threats prevented.

## Setup and testing

1. Installed Pi-hole in a Debian virtual machine on my Proxmox VE host.
2. Reserved the server's IPv4 address through DHCP so clients could keep using the same DNS address.
3. Tested a blocked domain with `nslookup` and checked the Pi-hole query log to confirm the server received the request and applied the block.

## Investigating a DNS outage

When websites stopped loading, I temporarily pointed a Windows client at a public resolver. Name resolution worked again, which narrowed the problem to the original DNS path. I compared the IPv4 and IPv6 DNS settings on the client and UniFi Cloud Gateway Ultra. The test didn't establish which setting caused the outage.

## Tracing a traffic spike

![Client request totals and blocked queries with client addresses removed](../assets/dns/clients.png)

I used the client rankings to decide which devices to investigate first. When I saw a spike while I was away, I compared timestamps with the domains in the query log. The requests lined up with Netflix activity. That gave me a likely explanation for the spike before changing any filtering rules.

I removed client addresses, the server hostname, domain history and infrastructure details from the screenshots.

[Home lab](home-lab.md) · [Portfolio](../README.md)
