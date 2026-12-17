# Home Lab: Proxmox, Windows and Pi-hole

## Purpose

Build practical IT administration and troubleshooting skills in a personal test environment without changing production systems.

## Equipment

- Dell OptiPlex 5060 Tower
- Intel Core i5-8600 processor
- 80 GB SSD and 2 TB HDD
- Proxmox VE host running Windows, Ubuntu and Debian guests
- 8-port network switch


## Work completed

1. Created and ran two Windows virtual machines for learning and testing.
2. Adjusted VM processor allocations to two cores during configuration.
3. Created example user identities for two employees, a manager, and an administrator to practice account organization.
4. Explored networking hardware, including an 8-port switch.

5. Connected to Ubuntu over SSH from Windows PowerShell.
6. Deployed [Wealth HQ](wealth-hq.md) in a Debian LXC container and configured systemd to start the app on boot.

## Troubleshooting DNS with Pi-hole

[See the DNS server setup, dashboard and client statistics](dns-server.md)

I installed Pi-hole in a Debian LXC container and reserved its IPv4 address in DHCP so clients could consistently reach the resolver. I used `nslookup` to test a blocked domain and checked Pi-hole's query log to verify that the request reached the server.

When websites stopped loading, I temporarily switched the Windows client's DNS server to 1.1.1.1. Names resolved again. That narrowed the problem to the original DNS path. I compared the IPv4 and IPv6 DNS settings on the client and UniFi Cloud Gateway Ultra. The test alone couldn't identify which setting caused the failure.

I also investigated a spike in DNS requests while I was away. The timestamps and domains matched Netflix activity. That helped me distinguish background traffic from a problem worth escalating.

## Next steps

- Document the Windows test accounts and group permissions.
- Test DNS resolution over IPv4 and IPv6 separately and record the results.
