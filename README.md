# Padma Bank Network Project

A four-office bank network built in Cisco Packet Tracer.

## Features
- VLSM subnetting of 10.80.20.0/22 into 10 subnets
- 4 routers (HO, DHK, CTG, SYL) connected with serial links
- Static routing: next-hop, directly attached and floating
- Backup link between HO and DHK using a floating static route (distance 200)
- DNS, web, mail and printer services

## Files
- `Padma_Bank.pkt`: the Packet Tracer file (open with Cisco Packet Tracer)
- `configs/`: router configurations
- `images/`: VLSM table and topology

## Failover test
When the main HO to DHK link is shut down, traffic moves to the backup link
and returns when the main link is restored.

## Tools
Cisco Packet Tracer
