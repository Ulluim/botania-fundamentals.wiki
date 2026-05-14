# ⚡ Performance Tips

If you are a server admin or a modpack creator trying to squeeze every last drop of performance out of Botania in a large environment, follow these best practices. Botania Fundamentals helps out of the box, but configuration is key.

## 1. Optimize Your Hopperhocks
In vanilla Botania, every Hopperhock scans a massive area (up to 21x21x21 blocks) every single tick. If a player places 10 Hopperhocks, that's 200 massive AABB collision checks per second.
*   **The Fix:** Navigate to `botaniafundamentals-common.toml` and find the `HOPPERHOCK_TICK_INTERVAL` setting.
*   **Recommendation:** Set this to `20` (1 second). Players won't notice the 1-second delay in item pickup, but your server TPS will skyrocket because you've reduced the load by 95%.

## 2. Leverage Spreader Transfer Capacities
In late-game Botania setups, players often build "Gatling Gun" arrays of 50+ Mana Spreaders firing constantly to transport mana from huge flower farms to pools. Every burst fired is an Entity that needs to be ticked, tracked, and rendered by the client.
*   **The Fix:** Use the `SPREADER_CAPACITY_MULTIPLIER` in the config.
*   **Recommendation:** By default, Botania Fundamentals sets this to `10.0`. This allows *one* Spreader to do the work of *ten*. Encourage your players to use fewer spreaders. Fewer spreaders = fewer entities = less server and client lag.

## 3. Passive Flowers (Hydroangeas)
If you enabled `disableDecay` for Hydroangeas, players might build massive fields of them. While they don't produce entities like spreaders, having 1,000 block entities ticking can add up.
*   **Recommendation:** If your server begins to struggle with massive passive flower farms, you can increase the `manaMultiplier` for Hydroangeas to `10.0` or `20.0`, and strictly limit the amount of flowers players can place per chunk (using server utility mods). Let one flower do the work of twenty!

## 4. Spreader "Target Full" Checks
Spreaders constantly check if the Mana Pool they are aiming at is full. If it is, they idle.
*   **The Fix:** Botania Fundamentals inherently optimizes this by adding a "Sleep" state.
*   **Recommendation:** Ensure `SPREADER_TARGET_RECHECK_DELAY` is kept at its default (`20`) or increased if you have players aiming hundreds of spreaders at permanently full pools. This puts the spreaders to sleep, preventing them from checking the pool's NBT data every single tick.
