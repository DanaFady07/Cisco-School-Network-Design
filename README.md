# School Network Design (Cisco Packet Tracer)

A segmented enterprise/school network topology designed and simulated using **Cisco Packet Tracer**, implementing VLAN isolation, Inter-VLAN routing, and core network services.

## Network Architecture & VLAN Segmentation
- **Hardware:** Cisco 2911 Router, Cisco 2960 Switches, dedicated servers, and departmental endpoints.
- **VLAN 10 (Administration):** `192.168.10.0/24` (Gateway: `192.168.10.1`)
- **VLAN 20 (Teachers):** `192.168.20.0/24` (Gateway: `192.168.20.1`)
- **VLAN 30 (Students):** `192.168.30.0/24` (Gateway: `192.168.30.1`)
- **VLAN 40 (Computer Lab):** `192.168.40.0/24` (Gateway: `192.168.40.1`)
- **VLAN 50 (Servers):** `192.168.50.0/24` (Gateway: `192.168.50.1`)

## Implemented Services & Protocols
- **Switching & Trunking:** Configured Access ports and IEEE 802.1Q Trunk links across switches.
- **Inter-VLAN Routing:** Implemented **Router-on-a-Stick** using sub-interfaces (`GigabitEthernet0/0.10` – `0/0.50`).
- **Core Network Services:** Configured **DHCP**, **DNS**, and **HTTP** servers, verified via end-to-end connectivity (`Ping`) and web access tests.
