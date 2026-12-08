# Home Network: Extending Wired Ethernet over Coax (MoCA)

## Problem

I wanted a wired connection for my NAS and my home computer in my bedroom, but:

- The Fios router (Verzion G3100) is downstairs
- Running new Ethernet wasn't an option (no drilling allowed)
- My room has an existing coax wall jack

## Investigation

Before changing anything, I mapped the existing network:

- G3100 router at 192.168.1.1
- eero on the stairs hallway acting as a second network: my PC's default gateway was 192.168.4.1, not the G3100
- Running `ipconfig` /all on cmd showed 192.168.4.1; `tracert 8.8.8.8` confirmed that the eero was double-NAT'd, showing two hops: 192.168.4.1 -> 192.168.1.1

## Solution: MoCA

MoCA adapters send Ethernet over existing coax wiring. After logging into the G3100's admin portal and digging through settings and configurations, I found that is support MoCA natively. With the support for MoCA, I was able to connect a single MoCA adapter to my room's coax jack and run Wi-Fi through it.

- **Adapter Model:** goCoax MoCA 2.5 Adapter (MA2500D)
- **PoE filter:** *Check on 2500D's admin portal* Not required for security: fiber runs directly to ONT, so in-home coax is not shared with neighbors the way cable TV coax is.
- **Adapter hardening:** Changed the MA2500's default admin password
- **MoCA Privacy:**

## Diagram

