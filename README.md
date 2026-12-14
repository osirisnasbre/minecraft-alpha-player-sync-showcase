[Portfolio](https://github.com/osirisnasbre)  /  [Minecraft](https://github.com/users/osirisnasbre/projects/8)

# Minecraft Alpha Player Sync

A Linux prototype for carrying a complete player save between two identities in the same **Minecraft Alpha 1.2.6** world. The NBT record includes inventory, health and position.

## The handoff

```mermaid
flowchart LR
    A[Player leaves] --> B{Save stable?}
    B -->|Yes| C[Back up destination]
    C --> D[Transfer player save]
    B -->|Uncertain| E[Hold next session]
```

The game can still be writing after a player disconnects. The controller checks for a stable file before copying it and keeps a backup so a failed transfer can be investigated.

## Test boundaries

The Python tests use synthetic saves and simulated sessions. The prototype is intended for disposable copies of a world. A player name alone cannot establish who is connecting.

**Tools** · Python 3.11+, Linux and the NBT save format
