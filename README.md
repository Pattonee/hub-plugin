<!-- pattone:header -->
<p align="center"><img src="images/preview.png" alt="HubPlugin" width="100%"/></p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-f26b1d?style=flat-square" alt="version 1.0.0"/>
  <img src="https://img.shields.io/badge/Paper-26.2-2b2b2b?style=flat-square&logo=papermc&logoColor=white" alt="Paper 26.2"/>
  <img src="https://img.shields.io/badge/Java-25-2b2b2b?style=flat-square&logo=openjdk&logoColor=white" alt="Java 25"/>
  <img src="https://img.shields.io/badge/build-Maven-2b2b2b?style=flat-square&logo=apachemaven&logoColor=white" alt="build Maven"/>
  <img src="https://img.shields.io/badge/source-private-3a3e47?style=flat-square" alt="source private"/>
</p>
<!-- /pattone:header -->

# 🏛️ HubPlugin

The server hub for **Paper** servers (Minecraft 26.2): a separate, empty world where **everyone lands on login** and regular players can't break or change anything. Players leave by clicking an **NPC**, which takes each of them back to the exact spot where they left the SMP.

## ⌨️ Commands (admin)

```
/hub spawn                   go to the hub spawn
/hub setspawn                set the hub spawn where you stand (including view direction)
/hub npc create [name]       create an NPC where you stand
/hub npc remove [id]         remove an NPC (no id: the closest one)
/hub npc list                list NPCs with present/missing status
/hub npc tp <id>             teleport to an NPC
/hub npc rename <id> <name>  rename (& colors, &#hex, MiniMessage)
/hub npc skin <id> <player>  use that player's skin
/hub npc pose <id> <pose>    standing, sneaking, sitting...
/smp                         enter the SMP even during maintenance
```

## ✨ Highlights

- Void hub world generated automatically
- Protected hub: no building, damage, hunger or item drops
- NPCs with custom names, skins and poses
- Remembers each player's last SMP location
- Maintenance mode with admin bypass

## 🧰 Tech

Java · Paper API · Maven

## 🔒 Source code

> [!NOTE]
> The source code is private: this page shows what the project does.
> Want something like this for your server or project? I build custom ones on commission: [pattideveloping.web.app](https://pattideveloping.web.app)

<!-- pattone:footer -->
---

<p align="center">
  <a href="https://pattideveloping.web.app"><img src="https://img.shields.io/badge/Commissions-open-f26b1d?style=for-the-badge" alt="Commissions open"/></a>
  <a href="https://www.fiverr.com/pattonee"><img src="https://img.shields.io/badge/Fiverr-pattonee-1dbf73?style=for-the-badge&logo=fiverr&logoColor=white" alt="Fiverr"/></a>
  <a href="https://github.com/Pattonee"><img src="https://img.shields.io/badge/More_projects-Pattonee-2b2b2b?style=for-the-badge&logo=github&logoColor=white" alt="More projects"/></a>
  <br/><sub>Made by <b>Pattone</b></sub>
</p>
