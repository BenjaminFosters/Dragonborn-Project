# Topology

> "Even demons forget their own work! Yet somehow we also got 5 forms for a name change... Ironic."
>
> - Leonardus Iracundus

```mermaid
flowchart TB
  net((libvirt NAT)) ---|WAN| rtr[breathson-rtr01]
  rtr ---|LAN| lan{{breathson-lan1}}
  lan --- fs["filesrv01 - File Server 1"]
  lan --- josh["Joshua's Laptop"]
  lan --- leo["Leonardus's Rocky Laptop"]
```

| Device ID               | Device Type         | Purpose                              | IP Address                                       |
| ----------------------- | ------------------- | ------------------------------------ | ------------------------------------------------ |
| `breathson-rtr01`       | Router (OPNsense)   | Traffic Router, Firewall, DNS Server | **WAN**: DHCP<br>`breathson-lan1`: `10.0.0.1/24` |
| `filesrv01`             | File Server (RL10)  | Serving SMB Traffic                  | `10.0.0.2/24`                                    |
| Leonardus' Rocky Laptop | Laptop (RL10)       | System Administration Laptop         | DHCP                                             |
| Joshua Laptop           | Laptop (Windows 10) | Joshua's Workstation                 | DHCP                                             |
