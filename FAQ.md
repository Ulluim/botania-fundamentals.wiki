# ❓ Frequently Asked Questions (FAQ)

### Can I install this on an existing world?
**Yes!** Botania Fundamentals modifies code logic dynamically. You can add it to an existing world, and your flowers will instantly start producing more mana, and your spreaders will instantly gain the new capacities.

### Will changing the Spreader capacity corrupt my world?
**No.** However, we recommend keeping the `capacityMultiplier` below `1000.0`. Minecraft handles mana with Integers, and if you push the numbers too high (beyond 2.14 billion), it could cause a mathematical overflow, leading to negative mana values.

### Do I need to install this on the client if I'm playing on a server?
**Yes.** While the optimizations and mana generation numbers happen on the Server, the Client needs the mod to correctly display the updated Lexica Botania documentation and to keep the visual HUDs (like the Spreader mana bar) synchronized.

### Is this mod available for Fabric/Quilt?
The mod is officially compiled for **Forge 1.20.1**. However, it is built to be 100% compatible with [Sinytra Connector](https://www.curseforge.com/minecraft/mc-mods/sinytra-connector). If you are putting together a Fabric modpack, simply use Sinytra Connector and this Forge jar will work flawlessly.

### Will you port this to 1.12.2 / 1.16.5 / 1.18.2?
Currently, our primary focus is on maintaining and expanding the **1.20.1** version. Downporting would require rewriting significant portions of the codebase due to how Botania's internal architecture changed across versions. We have no immediate plans to backport.

### Does this disable Botania's achievements?
**No.** Botania Fundamentals does not touch advancements or achievements. You will still unlock everything normally.