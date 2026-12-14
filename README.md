[Portfolio](https://github.com/osirisnasbre)  /  [Minecraft](https://github.com/users/osirisnasbre/projects/8)

# Minecraft Alpha Player Sync

A Linux prototype for carrying a complete player save between two identities in the same **Minecraft Alpha 1.2.6** world.

Imagine putting a tool in your inventory, taking damage and logging out halfway down a mineshaft. When you return under the second identity, you expect to find the same tool, the same health and the same position. Copying inventory slots alone would leave the second player somewhere else in the world.

The prototype reads Minecraft’s compressed NBT format and mirrors the entire player record. Both identities use the same world. The experiment covers one player alternating between names and assumes only one active session at a time.

## The handoff

```mermaid
flowchart LR
    A[Player leaves] --> B{Save stable?}
    B -->|Yes| C[Back up destination]
    C --> D[Transfer player save]
    B -->|Uncertain| E[Hold next session]
```

Disconnecting and finishing a disk write are separate events. The session controller waits for repeated checks to agree that the source save has settled. It keeps a backup of the destination and replaces the file atomically, so the next session can read a complete record.

The destination matters, too. If that file changes independently during the handoff, overwriting it could erase newer progress. The controller preserves the competing change and blocks further sessions for review.

## Two ways to study the same problem

- **One-time copy** — The standalone utility defaults to a dry run. It allows a proposed transfer to be examined before applying it to a disposable world.
- **Session controller** — The controller coordinates logins and logouts, tracks which identity played last and waits for a safe point to mirror the save.

## What the tests establish

The Python test suite creates temporary files and a simulated Alpha server. It exercises transfers in both directions, checks that alternating identities retain the latest inventory and verifies that a conflicting write survives. These tests require neither a game installation nor a live player account.

A username alone cannot establish who is connecting. The controller also assumes all sessions pass through it. The separate network isolation experiment sits outside the automated tests. This remains a prototype for disposable world copies.

**Tools** · Python 3.11+, Linux and the NBT save format
