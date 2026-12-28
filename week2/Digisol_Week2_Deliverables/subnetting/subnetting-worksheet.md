# Week 2 — Subnetting Worksheet

The problems below are worked examples for practising IPv4 subnet calculations.

## Problem 1
**Address:** 192.168.10.25/24  
**Mask:** 255.255.255.0  
**Network:** 192.168.10.0  
**Broadcast:** 192.168.10.255  
**Usable range:** 192.168.10.1–192.168.10.254  
**Usable hosts:** 254

## Problem 2
**Address:** 192.168.20.130/25  
**Mask:** 255.255.255.128  
**Network:** 192.168.20.128  
**Broadcast:** 192.168.20.255  
**Usable range:** 192.168.20.129–192.168.20.254  
**Usable hosts:** 126

## Problem 3
**Address:** 10.0.0.70/26  
**Mask:** 255.255.255.192  
**Network:** 10.0.0.64  
**Broadcast:** 10.0.0.127  
**Usable range:** 10.0.0.65–10.0.0.126  
**Usable hosts:** 62

## Problem 4
**Address:** 172.16.5.200/27  
**Mask:** 255.255.255.224  
**Network:** 172.16.5.192  
**Broadcast:** 172.16.5.223  
**Usable range:** 172.16.5.193–172.16.5.222  
**Usable hosts:** 30

## Problem 5
**Address:** 192.168.1.14/28  
**Mask:** 255.255.255.240  
**Network:** 192.168.1.0  
**Broadcast:** 192.168.1.15  
**Usable range:** 192.168.1.1–192.168.1.14  
**Usable hosts:** 14

## Problem 6
**Address:** 10.10.10.190/27  
**Mask:** 255.255.255.224  
**Network:** 10.10.10.160  
**Broadcast:** 10.10.10.191  
**Usable range:** 10.10.10.161–10.10.10.190  
**Usable hosts:** 30

## Problem 7
**Address:** 192.168.50.75/26  
**Mask:** 255.255.255.192  
**Network:** 192.168.50.64  
**Broadcast:** 192.168.50.127  
**Usable range:** 192.168.50.65–192.168.50.126  
**Usable hosts:** 62

## Problem 8
**Address:** 172.20.10.9/29  
**Mask:** 255.255.255.248  
**Network:** 172.20.10.8  
**Broadcast:** 172.20.10.15  
**Usable range:** 172.20.10.9–172.20.10.14  
**Usable hosts:** 6

## Problem 9
**Address:** 10.1.4.250/23  
**Mask:** 255.255.254.0  
**Network:** 10.1.4.0  
**Broadcast:** 10.1.5.255  
**Usable range:** 10.1.4.1–10.1.5.254  
**Usable hosts:** 510

## Problem 10
**Address:** 192.168.100.200/30  
**Mask:** 255.255.255.252  
**Network:** 192.168.100.200  
**Broadcast:** 192.168.100.203  
**Usable range:** 192.168.100.201–192.168.100.202  
**Usable hosts:** 2

## Splitting a /16 into /24 networks
A /16 network uses 16 network bits. A /24 uses 24 network bits. Borrowing 8 host bits creates 2^8 = 256 subnets. Each /24 has 2^8 = 256 total addresses, normally 254 usable host addresses.

Example using 10.50.0.0/16:
- First subnet: 10.50.0.0/24
- Second subnet: 10.50.1.0/24
- Third subnet: 10.50.2.0/24
- Final subnet: 10.50.255.0/24
