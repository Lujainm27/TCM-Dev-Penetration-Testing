# 01 – Network Reconnaissance

## Objective

The objective of the reconnaissance phase was to identify the target's exposed ports, running services, and potential entry points for further investigation.

## Target Information

- Target IP: `192.168.244.144`
- Attacker: Kali Linux `192.168.244.150`

## Nmap Scanning

Nmap was used to identify open ports and running services on the target.

### Discovered Services

| Port | State | Service | Version |
|---|---|---|---|
| 22/tcp | Open | SSH | OpenSSH 7.9p1 |
| 80/tcp | Open | HTTP | Apache 2.4.38 |
| 111/tcp | Open | RPCBind | RPC |
| 2049/tcp | Open | NFS | NFS 3–4 |
| 8080/tcp | Open | HTTP | Apache 2.4.38 |

### Additional Observations

The scan revealed several interesting details:

- SSH was running on port 22.
- Apache HTTP services were available on ports 80 and 8080.
- The HTTP service on port 80 displayed a Bolt installation error.
- RPCBind was exposing RPC service information.
- NFS was available on port 2049.
- The web service on port 8080 exposed PHP information through a phpinfo page.
- The reported PHP version was 7.3.27.

## Analysis

The exposed NFS and RPCBind services were particularly interesting because they provided an opportunity to investigate accessible network shares.

The two HTTP services also warranted further investigation to identify available directories and potential application vulnerabilities.

Based on these findings, I prioritized web enumeration and NFS enumeration.

## Key Takeaways

- Identified five open TCP ports.
- Discovered an exposed NFS service.
- Identified multiple web services.
- Collected service and version information for further investigation.

## Evidence

See `Screenshots/` for the initial Nmap scan.
