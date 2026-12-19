# Awesome-Multi-Domain-Defense-Operations

# Top Multi-Domain Defense Operations Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on JADC2 / C4ISR Command & Control, Tactical Awareness Kits (TAK), Multi-Domain Simulation & Edge Mesh Networking*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms / proprietary defense ecosystems** and **open-source projects** for **Multi-Domain Defense Operations**. These systems synchronize intelligence, surveillance, reconnaissance (ISR), battle management, and autonomous effectors across Land, Air, Sea, Space, and Cyber domains to create a unified Common Operating Picture (COP) and accelerate sensor-to-shooter decision loops.

**Examples** include Palantir Multi-Domain Operations, Anduril Lattice, L3Harris, Northrop Grumman, Lockheed Martin, Raytheon, BAE Systems, Saab, Thales, and Shield AI (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted TAK (Team Awareness Kit) servers, Cursor-on-Target (CoT) message routers, multi-domain C4ISR dashboards, tactical edge mesh networks, autonomous drone swarms, and multi-agent defense simulation environments — ideal for defense technologists, researchers, emergency response engineers, and dual-use developers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palantir Multi-Domain Operations (Gotham / AIP / TITAN)](https://palantir.com)**  
  AI-enabled defense operating system unifying satellite, radar, SIGINT, and ground sensor feeds into real-time targeting and battle management workflows.

- **[Anduril Lattice](https://anduril.com)**  
  Autonomous command-and-control software platform fusing multi-domain sensors, counter-UAS systems, and unmanned vehicles into a single tactical picture.

- **[L3Harris Technologies](https://l3harris.com)**  
  Multi-domain tactical communications, resilient waveform networking, space ISR, and electronic warfare integration systems.

- **[Northrop Grumman (IBCS / JADC2)](https://northropgrumman.com)**  
  Integrated Battle Command System connecting disparate air, missile, space, and ground sensors and effectors across unified fire-control networks.

- **[Lockheed Martin (MDC2)](https://lockheedmartin.com)**  
  Multi-Domain Command and Control architecture synchronizing air, land, sea, space, and cyber operations with AI-assisted mission planning.

- **[Raytheon (RTX)](https://rtx.com)**  
  Multi-domain radar, sensor fusion, air and missile defense command systems, and tactical battle management suites.

- **[BAE Systems](https://baesystems.com)**  
  Multi-domain electronic warfare, battle management software, intelligence analytics, and autonomous naval/ground platforms.

- **[Saab (9LV / Giraffe)](https://saab.com)**  
  Naval and joint multi-domain C4I combat management systems, multi-mission radars, and tactical situational awareness platforms.

- **[Thales](https://thalesgroup.com)**  
  Tactical C4ISR networks, collaborative combat clouds, electronic warfare suites, and secure satellite/radio communications.

- **[Shield AI (Hivemind)](https://shield.ai)**  
  Autonomous edge AI pilot enabling unmanned aircraft and multi-domain drone teams to operate and coordinate without GPS or communications.

## Open-Source GitHub Projects

- **[ATAK-CIV (Android Team Awareness Kit)](https://github.com/deptofdefense/AndroidTacticalAssaultKit-CIV)**  
  Official open-source civilian geospatial-temporal situational awareness and tactical mapping client utilizing the Cursor-on-Target (CoT) protocol.

- **[TAK Server](https://github.com/TAK-Product-Center/Server)**  
  Official open-source tactical information management server routing encrypted CoT telemetry, mission packages, and live video across TAK clients.

- **[OpenTAKServer (OTS)](https://github.com/brian7704/OpenTAKServer)**  
  Lightweight Python-based open-source TAK server supporting ATAK, iTAK, and WinTAK with live web maps, video streaming, and Raspberry Pi deployment.

- **[FreeTAKServer (FTS)](https://github.com/FreeTAKTeam/FreeTakServer)**  
  Cross-platform Python 3 TAK server supporting multi-node federation, REST APIs, data packages, and ExCheck mission checklists.

- **[OpenWar Intelligence](https://github.com/federicocappa/openwar-intelligence)**  
  Browser-based open-source military C4ISR and OSINT dashboard fusing live ADS-B aircraft, naval AIS, CelesTrak satellites, and thermal hotspots.

- **[WarMatrix](https://github.com/WarMatrixAI/WarMatrix)**  
  3D tactical simulation and command console providing a unified operational dashboard across Land, Air, and Sea domains with local LLM analytics.

- **[TacticalMesh](https://github.com/TamTunnel/TacticalMesh)**  
  Open-source tactical edge networking platform connecting vehicles, dismounted units, and sensors in contested or disconnected environments.

- **[Meshtastic](https://github.com)**  
  Open-source off-grid LoRa mesh networking firmware widely integrated with ATAK plugins for resilient, infrastructure-free tactical telemetry.

- **[PX4 Autopilot](https://github.com)**  
  Industry-standard open-source flight control software powering autonomous aerial, ground, and marine unmanned systems with MAVLink integration.

- **[ArduPilot](https://github.com)**  
  Mature open-source multi-domain autopilot suite supporting fixed-wing UAVs, multirotors, rovers, boats, and autonomous submarines.

- **[ROS 2 (Robot Operating System)](https://github.com)**  
  Real-time DDS-based middleware framework powering distributed multi-sensor perception and autonomous multi-vehicle defense robotics.

- **[Panopticon AI](https://github.com/Panopticon-AI-team)**  
  Apache 2.0 web-based military simulation and wargaming platform compatible with Gymnasium for multi-agent reinforcement learning research.

- **[W4A (Wargaming for All)](https://github.com/CodeMetalAI/w4a)**  
  Multi-agent reinforcement learning environment for air, surface, and ground tactical combat engagements built on PettingZoo.

- **[OpenDIS](https://github.com)**  
  Open-source implementations of the IEEE 1278 Distributed Interactive Simulation (DIS) protocol for linking multi-domain military simulators.

- **[OpenRTI](https://sourceforge.net)**  
  Open-source implementation of the IEEE 1516 High Level Architecture (HLA) standard for federated multi-domain defense modeling and simulation.

- **[CesiumJS](https://github.com)**  
  Open-source 3D geospatial globe and map engine used to visualize orbital satellites, air tracks, terrain line-of-sight, and tactical C2 layers.

- **[adsbcot & ais-cot Gateways](https://gist.github.com/fieldmapper/2756ae29bff337ec7bda5d25f310c772)**  
  Open-source Cursor-on-Target protocol bridges injecting live ADS-B aviation transponders and maritime AIS vessel feeds directly into TAK servers.

### Additional Strong Open-Source Options

- **[GoATAK](https://github.com/FreeTAKTeam/openTAKpickList)** for high-concurrency Golang Cursor-on-Target (CoT) routing and TAK server experimentation.
- **[WarAgent](https://github.com/agiresearch/WarAgent)** for LLM-based multi-agent strategic simulation and conflict decision modeling.
- **[wargame_multi-agent](https://github.com/Mutlaq124/wargame_multi-agent)** for hierarchical C3 multi-agent combat simulation with radar, SAMs, and spatial reasoning.
- **[GNU Radio](https://github.com)** for software-defined radio (SDR) signal intelligence (SIGINT), spectrum monitoring, and electronic warfare R&D.
- **[OpenCPN](https://github.com)** for open-source maritime chart plotting, radar overlay, and naval situational awareness.

**Frameworks for building custom systems**: Combine **OpenTAKServer / TAK Server** with **ATAK-CIV**, **Meshtastic**, **adsbcot**, **PX4 / ROS 2**, and **CesiumJS** for a complete, open-standards multi-domain situational awareness and C2 stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Multi-domain defense and dual-use technologies are subject to export control laws (ITAR, EAR), spectrum regulations, and national security compliance frameworks.
- Self-hosted open-source C2 and tactical mesh tools require military-grade cryptographic hardening (X.509 mutual TLS, FIPS-validated encryption, TEMPEST/OPSEC controls) before operational use.

---

**Made for defense technologists, C4ISR architects, autonomy researchers, emergency responders, and open-source builders.**  
Let's make multi-domain situational awareness and tactical interoperability more open, resilient, and modular.
