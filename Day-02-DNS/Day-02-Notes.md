# Day 02 – DNS (Domain Name System)

## 1. What is DNS?

DNS stands for Domain Name System.

It is a system that converts human-readable domain names into IP addresses so that computers can locate servers on the internet.

**Example:**
- Domain name: google.com
- DNS finds the corresponding IP address.
- Browser uses that IP address to connect to Google's server.

## 2. Why is DNS Required?

- Humans remember website names more easily than IP addresses.
- Computers use IP addresses to communicate over networks.
- DNS connects domain names with their corresponding IP addresses.
- It makes accessing websites easier.

## 3. What is an IP Address?

An IP (Internet Protocol) address is a logical address assigned to a device or network interface to identify it and enable communication over a network.

### Types of IP Addresses

**IPv4:**
- Uses 32-bit addressing.
- Written in decimal format.
- Contains four numbers separated by dots.
- Example: 192.168.1.1

**IPv6:**
- Uses 128-bit addressing.
- Written in hexadecimal format.
- Contains groups separated by colons.
- Example: 2001:4860:4860::8888

### IPv4 vs IPv6

| IPv4 | IPv6 |
|---|---|
| 32-bit address | 128-bit address |
| Decimal format | Hexadecimal format |
| Uses dots | Uses colons |
| Smaller address space | Much larger address space |

## 4. How DNS Works (DNS Resolution Process)

1. User enters a website name in the browser.
2. Browser checks its DNS cache.
3. If the IP is not cached, a DNS resolver is contacted.
4. The resolver searches for the corresponding IP address.
5. The resolver returns the IP address.
6. Browser connects to the web server.

## 5. What is a DNS Resolver?

A DNS resolver is a server that receives DNS queries from clients and helps find the IP address associated with a domain name.

## 6. Types of DNS Records

DNS records contain information about a domain name.

| Record | Function |
|---|---|
| A | Maps domain name to IPv4 address |
| AAAA | Maps domain name to IPv6 address |
| CNAME | Maps one domain name to another domain name |
| MX | Specifies mail servers for receiving emails |
| NS | Specifies authoritative name servers |
| TXT | Stores text information associated with a domain |

## 7. What is NSLOOKUP?

NSLOOKUP stands for Name Server Lookup.

It is a command-line tool used to query DNS servers and retrieve information about domain names and IP addresses.

**Example:**

```cmd
nslookup google.com
```

It displays DNS server information and the IP address associated with the domain.

### Important NSLOOKUP Commands

```cmd
nslookup google.com
nslookup github.com
nslookup -type=A google.com
nslookup -type=MX google.com
nslookup -type=AAAA google.com
```

## 8. What is 8.8.8.8?

8.8.8.8 is the IPv4 address of Google's public DNS resolver.

It helps translate domain names into IP addresses.

**Example:**

```cmd
nslookup google.com 8.8.8.8
```

This command sends the DNS query to Google's public DNS resolver.

## 9. Authoritative vs Non-authoritative Answer

**Authoritative Answer:**
- Comes directly from an authoritative DNS server for the requested domain.
- The server has authority over the relevant DNS records.

**Non-authoritative Answer:**
- Comes from a DNS resolver rather than directly from the domain's authoritative server.
- The resolver may have obtained the answer through another DNS server or its cache.
- It does not mean the answer is incorrect.

## 10. Useful Windows Network Commands

| Command | Purpose |
|---|---|
| nslookup | Queries DNS information |
| ipconfig | Displays IP configuration |
| ipconfig /all | Displays detailed network configuration |
| ping | Tests network connectivity |
| tracert | Displays the route packets take to a destination |

## 11. What I Learned Today

- Understood DNS and its importance in networking.
- Learned the difference between IPv4 and IPv6.
- Studied different DNS record types.
- Understood the DNS resolution process.
- Learned how to use NSLOOKUP in Windows Command Prompt.
- Tested Google's public DNS resolver.
- Understood authoritative and non-authoritative DNS responses.
- Explored basic Windows networking commands.

## Conclusion

DNS plays an important role in internet communication by translating human-readable domain names into IP addresses. It allows users to access websites without remembering numerical IP addresses.
