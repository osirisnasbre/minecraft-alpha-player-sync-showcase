[Portfolio](https://github.com/osirisnasbre)  /  [Minecraft](https://github.com/users/osirisnasbre/projects/8)

# Minecraft Alpha Player Sync

A Linux prototype for carrying the complete state of one player between two identities in the same **Minecraft Alpha 1.2.6** world. I built this experiment around a deceptively simple question. When a player leaves under one name and rejoins under another, which moment in the game should the second session resume?

Imagine putting a tool in your inventory, taking damage and logging out halfway down a tunnel. When you return under the second name, you expect to find the same tool, the same health and the same position. Transferring just the inventory could put the right tool in your hand while leaving you somewhere else in the world.

The experiment treats both names as alternate identities for a single player. Only one session may be active at a time. The world stays in place, and the prototype mirrors the player record associated with the session that just finished.

<table>
<tr>
<td width="33%" valign="top"><strong>Environment</strong><br>Minecraft Alpha</td>
<td width="33%" valign="top"><strong>Focus</strong><br>Player state transfer</td>
<td width="33%" valign="top"><strong>Highlight</strong><br>Linux prototype</td>
</tr>
</table>

<details>
<summary><strong>Contents</strong></summary>

1. [Technical stack](#technical-stack)
1. [Following one trip underground](#following-one-trip-underground)
1. [Where the game ends and the file begins](#where-the-game-ends-and-the-file-begins)
1. [Reading and writing the player record](#reading-and-writing-the-player-record)
1. [Two ways to examine a transfer](#two-ways-to-examine-a-transfer)
1. [Reconstructing a failed transfer](#reconstructing-a-failed-transfer)
1. [How the tests put pressure on the design](#how-the-tests-put-pressure-on-the-design)
1. [What remains outside the experiment](#what-remains-outside-the-experiment)

</details>

## Technical stack

| Technology | Role in this project |
| --- | --- |
| Python 3.11+ | The controller uses asyncio to coordinate sessions and wait for the player save to settle before a handoff. |
| Gzip and NBT | Python’s gzip and struct modules read compressed saves and interpret the binary tag types used by Minecraft Alpha. The transfer works on the complete player record. |
| Linux file locking | The fcntl module coordinates access to the save files so that two transfer attempts cannot write at the same time. |
| Python tests | A simulated server exercises delayed saves and overlapping login attempts without putting a live world at risk. |

## Following one trip underground

Consider two test identities, A and B, that start with matching saves. A joins, walks underground, picks up a block and leaves. While the server finishes writing A's progress, B attempts to connect. Allowing that login immediately would let B start from an older position with an older inventory. By the time the mirror completed, the game might already have loaded that older record into memory.

The controller holds the next session until the handoff finishes. Once it accepts the new save, it backs up B's previous record, transfers the updated state and checks the result. B can then resume underground. If B climbs back to the surface and leaves, the direction reverses. On the next successful handoff, A receives the progress made as B.

```mermaid
sequenceDiagram
    accTitle: One player switching between two names
    accDescr: A leaves underground. B waits for the save, resumes underground and returns to the surface. A resumes there after the second handoff.
    participant A as Identity A
    participant C as Controller
    participant B as Identity B
    A->>C: Leave underground
    B->>C: Request login
    Note over C,B: Wait for A's final save
    C->>C: Copy A to B and verify
    C-->>B: Resume underground
    B->>C: Leave at the surface
    C->>C: Copy B to A and verify
    C-->>A: Resume at the surface
```

This return trip matters. A fixed copy direction would quietly discard every change made while playing as B. The controller keeps track of which identity played last and uses that session to decide which record can supply the next update.

## Where the game ends and the file begins

```mermaid
flowchart TD
    accTitle: Checks before the next login
    accDescr: A timeout or an unexpected write prevents a handoff. Equal records require no copy. A changed record needs a backup and a verified replacement.
    A["Wait for the final save"] -->|Timeout| H["Hold next login"]
    A -->|Stable| C["Compare destination with baseline"]
    C -->|Unexpected change| H
    C -->|Unchanged| D["Compare player records"]
    D -->|Equal| G["Allow next login"]
    D -->|Different| E["Back up, replace and verify"]
    E -->|Success| G
    E -->|Failure| H
```

Disconnecting, finishing a disk write and being ready for another login are three separate events. A player can disappear from the network before the game finishes saving. A fixed delay is a poor way to bridge that gap. A short wait risks reading incomplete data, while a long wait makes ordinary reconnects unnecessarily slow.

The Linux controller watches for the save file to move into place and checks that subsequent observations agree. A timeout bounds that wait. An unexpected disconnect still goes through the save checks, because losing a connection says little about the final state of the player file. If the expected evidence never arrives, the controller stops the handoff and keeps the next session on hold.

The controller also needs to know what happened on the receiving side. Suppose a separate process updated B's record while A was playing. That change could represent progress the controller never observed. The prototype compares the destination with its earlier baseline. If it detects a competing update, it preserves the changed file and stops for review. Picking whichever file has the newer timestamp would hide the disagreement.

## Reading and writing the player record

Minecraft stores the player data in compressed **Named Binary Tag** format, usually called NBT. An NBT record is a tree of typed values. A list of items sits alongside other fields, and even two values that look identical when printed can have different binary representations. The Python reader retains those types as it works through the structure.

The parser checks the outer compound and the inventory list before a transfer. It also rejects malformed lengths, unexpected ends of data and bytes left over after the root record. These checks address different failures. A file can be readable by the operating system yet incomplete as an NBT document. A complete document can also lack the inventory structure the prototype expects from a player.

The destination has its own protection during a write. The controller saves the original bytes outside the live player directory and checks the backup digest. It prepares a replacement, validates the serialized record and uses an atomic replacement so readers see a complete file. Afterward, it checks the resulting NBT, file metadata and digest. The rollback test deliberately interrupts a replacement and checks that the original destination bytes survive.

### Deciding when two saves are already equivalent

There are two useful definitions of equality in this project. A reader of the player record cares about the values the game will load. A backup routine cares about retaining the exact bytes that were present before an operation. The controller uses each definition where it belongs.

For example, a compressed file carries information about the compression process as well as the data inside it. Two files can describe the same player state without having identical compressed bytes. If the controller used only a file digest to decide whether to mirror a record, it could replace a perfectly usable destination every time the encoding differed.

The controller decodes the two records, checks their root names and compares their contents. When the player values already agree, it records that no replacement was needed. A player who logged in briefly and made no change can therefore pass through the handoff without creating another redundant copy of the receiving record.

A different rule applies to a destination that changes during play. Here, the controller wants evidence that nobody else has written to the receiving file since the session began. An unexpected change to those bytes deserves attention even if the game might interpret the new contents in the same way. The comparison against the earlier digest takes place before the controller decides that two saves are equivalent.

### Preserving the receiving file's conventions

When the values differ, the transfer copies the source compound into a separate record. It keeps the target's root name and preserves its choice of compressed or uncompressed storage. An explicit comparison of root names prevents the session controller from silently treating incompatible records as an ordinary pair.

A second pass through the decoder checks the bytes the controller intends to install. This is a useful place to catch an encoding mistake. Reading a valid source establishes that the parser understood it. Serializing the result and then reading it back checks a different part of the implementation. The player data can survive the first step and still be damaged by a mistake in the writer.

There is a similar distinction at the filesystem level. Writing out a new file gives the program a chance to finish its contents before making them visible. The new file also needs the ownership and access mode the server expects. A replacement containing the right NBT values would still be a poor result if the game could no longer read it.

## Two ways to examine a transfer

| Component | Question it helps answer |
| --- | --- |
| Standalone utility | What would a single transfer do to these two test saves? |
| Session controller | When is it safe to transfer progress and allow the next login? |

The standalone utility defaults to a dry run. It gives the person inspecting a disposable world a chance to review a proposed copy before applying it. It also refuses to overwrite a destination from an empty inventory. That conservative choice has a trade-off. An empty inventory can be legitimate after a player has put everything in a chest, so the utility may decline a transfer a human would approve.

The session controller tackles the timing problem. It coordinates the two identities, keeps a record of session phases and checks the state it finds at startup. If a previous run stopped during an active session, a restart cannot by itself establish whether the last save reached disk. The controller stays closed rather than silently choosing a winner.

## Reconstructing a failed transfer

The controller records stages of the operation so that a person investigating a failed session can tell how far it got. A session identifier connects the events associated with one period of play. A generation number places the operation in sequence with the earlier handoffs. That is especially helpful when the player alternates identities several times within a short period.

### Before the replacement

The preparation record describes the source, the original target, the expected replacement and the backup. Their digests let the reviewer compare a file found after a failure with the versions that took part in the operation. This record is written after the replacement data has passed the in-memory checks and before the controller publishes the new file.

Imagine a failure at that point. Finding a preparation record establishes that the controller reached a particular stage. It does not prove that the target changed. The reviewer still has to examine what is present on disk. A second check of the file signatures just before replacement also gives the controller an opportunity to detect changes since the earlier read.

### After the replacement

The controller reopens the destination and compares its contents with the expected player state. It checks the file's ownership and permissions, then compares the actual bytes with the digest of the prepared replacement. A successful operation gets a completion record only after the checks pass.

A failure during this phase has a different consequence from a rejected source file. The receiving file may already have changed. The controller attempts to put the original bytes back, verifies the restored digest and records the rollback. If that recovery itself fails, the operation reports the additional failure. A caller should never have to infer from a generic transfer error whether the original file survived.

### A record of an uneventful session

A handoff that needs no write also produces an operation record. Otherwise, a reviewer looking at a sequence of sessions might mistake an unchanged save for a missing transfer. Recording the decision makes the quiet case distinguishable from a session that never reached its final checks.

## How the tests put pressure on the design

A simulated Alpha server lets the Python tests control exactly when a save appears. One test delays completion while another identity tries to join. Another disconnects the player unexpectedly. The important observation in both cases is whether a second session can begin before the first player's progress is accounted for.

Other tests feed the controller corrupt NBT, leave a save incomplete, modify the destination independently and interrupt a replacement. For each case, the test can examine the actual files in a temporary directory. That is stronger evidence than checking a return message alone. A transfer can report failure and still leave damaged data behind.

The suite also tests alternating sessions in both directions. Those scenarios check the central promise of the prototype over several handoffs, including whether the latest inventory remains available to the next identity. They run without a game installation or a live player account.

### Reading a test as a sequence of observations

Take the delayed-save scenario. The controller has seen a disconnect and the simulated server has work left to do. During that interval, a second identity should be unable to start playing. Once the simulated save reaches its final location and passes validation, the next session can use the mirrored record. Looking solely at the two files after the test has finished would miss a possible error in the interval between those observations.

The interruption test examines a different boundary. A replacement function performs its work and then reports a failure. From the caller's perspective, the error arrives after the file may already have changed. The test compares the target with the exact bytes it held before the transfer. That comparison would catch a recovery routine that merely reconstructed a similar player record.

A third case restarts the controller while its saved state still describes an active session. A clean process startup is possible even with unfinished work from a previous run. The expected outcome is a closed controller that requires review. Automatically reopening would allow new progress to accumulate on top of an uncertain handoff.

Taken together, these tests evaluate the order in which events become visible to the game, the integrity of the resulting files and the controller's behavior after a failure. The three questions require different observations even though they all arise from the same short trip between two player names.

### A practical check inside a copied world

For a manual trial, I would choose a location that is easy to recognize and carry a small set of ordinary items in a deliberate order. After a clean disconnect and a completed handoff, the receiving player should recognize the location and find those items in the expected slots. Moving one item before returning to the original name makes the second journey distinguishable from the first.

That final change is especially useful. If the second session simply loaded a stale record that happened to resemble the first one, a quick glance at the scenery might suggest success. Checking the newly occupied slot on the return journey gives a concrete observation of progress flowing back in the other direction. A disposable copy also lets the original world remain an independent reference while the two test records change.

## What remains outside the experiment

The controller assumes every session passes through it. A username alone cannot prove who is connecting, and an unobserved session would break the assumption of a single writer. The separate network isolation experiment sits outside the automated test coverage.

This is a prototype for disposable copies of an Alpha world. The tests establish behavior under controlled conditions. They cannot establish that every real server, filesystem or interrupted game session will produce the same sequence of events. I would keep an independent world backup even when testing the individual player backups.

**Tools** · Python 3.11+, Linux and the NBT save format
