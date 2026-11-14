# Frequently Asked Questions

## General

**What is Download Mod?**
A client-side Fabric mod that lets you search Modrinth and install mods,
resource packs, shaders and data packs from inside Minecraft.

**Which Minecraft versions are supported?**
Minecraft 1.21.11 with Fabric. Java 21 is required.

**Does it work with Forge, NeoForge or Quilt?**
Not at the moment. There is only a Fabric build.

**Does it work on servers?**
It is a client-side mod. Install it on your own game, not on the server.

**Can it download from CurseForge?**
No. It only uses Modrinth.

**Is it available in other languages?**
Not yet. The interface is English only.

**Is it made by Modrinth?**
No. It uses Modrinth's public API but is not affiliated with Modrinth.

## Safety and Privacy

**Does it install things by itself?**
No. You always see the full file list and confirm first.

**Will it restart my game without asking?**
No. Restarting only happens when you press the button and confirm.

**Are the downloaded files safe?**
Files only come from `cdn.modrinth.com` and each one is checked against
the SHA-512 hash from Modrinth. If the hash is missing or wrong, the file
is deleted and the install stops.

**Does it collect my data?**
No accounts, no analytics, no telemetry. See the
"Safety and network use" section in the README for exactly what is sent.

**Why does it send file hashes to Modrinth?**
To recognize which projects you already have installed, the same way
launchers do. File names, contents and paths are never sent.

## Usage

**How do I update a mod?**
Open the mod in search. If a newer version exists, the button shows
**Update to <version>**.

**Can I install an older version?**
Yes. Press **Versions** and pick the one you want.

**Why can't I see the Shaders tab?**
Install Iris. The tab only shows when Iris is present.

**Why is a dependency missing from the list?**
Required dependencies are added automatically. Optional ones are not.

**Can I remove a dependency from the download?**
Yes, with the **x** button next to it, but removing a required one
shows a warning because the mod may not start.

**Why does my data pack not show up?**
Run `/reload` in the world (needs cheats or operator rights) or reopen it.

## Problems

**The restart did not work.**
See [Troubleshooting](Troubleshooting).

**Why is my update not active yet?**
The old file is still in use by the running game. Close or restart
Minecraft and it is swapped automatically.