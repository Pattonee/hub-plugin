# 🏛️ HubPlugin

The server hub for **Paper** servers (Minecraft 26.2): a separate, empty world where **everyone lands on login** and regular players can't break or change anything. Players leave by clicking an **NPC**, which takes each of them back to the exact spot where they left the SMP.

## Commands (admin)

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

## Highlights

- Void hub world generated automatically
- Protected hub: no building, damage, hunger or item drops
- NPCs with custom names, skins and poses
- Remembers each player's last SMP location
- Maintenance mode with admin bypass

## Tech

Java · Paper API · Maven

## Source code

The source code is private. This page shows what the project does.
Want something like this for your server or project? I build custom ones on commission: [pattideveloping.web.app](https://pattideveloping.web.app)

---

Made by **Stefano Patti** · Commissions open: [pattideveloping.web.app](https://pattideveloping.web.app)
