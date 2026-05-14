# 🤝 Compatibility

We've designed **Botania Fundamentals** with the "do no harm" philosophy. The mod strictly avoids hard overwrites of Botania's base code, relying exclusively on safe `@Inject`, `@Redirect`, and `@ModifyArg` Mixins. 

This means it is highly compatible with almost every other mod in the ecosystem.

## ✅ Known Compatible Mods
*   **[Sinytra Connector](https://www.curseforge.com/minecraft/mc-mods/sinytra-connector)**: Fully compatible. Our code does not rely on obfuscated field names (`@Shadow`), preventing `MixinTransformerErrors` during Fabric/Forge bridging.
*   **[MythicBotany](https://www.curseforge.com/minecraft/mc-mods/mythicbotany)**: Fully compatible. Spreaders and flowers from Mythic Botany should respect Botania's base logic and interact seamlessly with our tweaks.
*   **[Botany Pots](https://www.curseforge.com/minecraft/mc-mods/botany-pots)**: Fully compatible.
*   **All major optimization mods** (e.g., Rubidium, Embeddium, Oculus, Canary, FerriteCore): Fully compatible.

## ⚠️ Potential Conflicts
Because we intercept `tickFlower()` and `getEntitiesOfClass()` in Botania's code:
*   Mods that drastically rewrite Botania's block entities (like full rewrites of the Hopperhock or Spreader mechanics) might conflict or overwrite our optimizations. If you encounter a mod that stops our config multipliers from applying, please report it on our issue tracker!

*Note: If you encounter an unexpected crash, please ensure it originates from `botaniafundamentals` before reporting. In massive modpacks, stacktraces can sometimes point to Mixins even if the root cause was another mod.*
