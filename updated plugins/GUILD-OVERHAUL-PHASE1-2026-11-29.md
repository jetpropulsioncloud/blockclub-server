# Guild Overhaul Phase 1 — November 29, 2026

**Private playtest candidates only. Live Paper verification pending.** This manifest records locally built artifacts; the binaries listed below have NOT been uploaded by this commit.

| Artifact | SHA-256 |
|---|---|
| `LevelTools-2.1.5-BlockClub-IntegratedForge-TEST.jar` | `b51e51bfa13b7aaecfd9d6de121f1056a59cfa4d62bfd9b915a61c3208c621b0` |
| `ExpandedCooking-2.2.0-BlockClub-Nourishment-TEST.jar` | `7ff14a2483257d3986a53c46a56eb32357ecf3621a8e0e81004f333a490a0482` |
| `BlockClubTrade-0.1.8-Debug.jar` | `a8cfb6c0595b6ae622d05c1de8d6fbd72253376d28cfc0b2879a697fd7eca9ed` |
| `BlockClub-Guild-Phase1-Integrated-TEST.zip` | `df9cd721eb886ab178ee19aaf8003c0ed95a179683d254d27dbe0e798a5c0e36` |

The ZIP contains the guild JARs, configuration, source for new modules, integration code and test notes. The Trade debug JAR is separate. The ZIP is preferred for deployment documentation.

## Installation constraints
- Use only one LevelTools, one ExpandedCooking, and one BlockClubTrade JAR. Integrated Forge supersedes the standalone Forge JAR and earlier LevelTools test builds.
- Keep existing FarmingUpgrade, GuildMechanics, IronswornGuard, LevelToolsArmor and EcoEnchants pending integration testing.
- Hearthbound starts with fresh plant/animal XP pools; no migration requested. Preserve old player data as backup.
- Back up configurations; merge supplied LevelTools profiles and generate/merge new ExpandedCooking configuration.
- Guild builds compiled against local API signatures, not the official Paper dependency. Test on a private Paper server first. Offline tests do not establish TPS or live transaction safety.
- Thrown trident XP, dirt-path XP, hoe functionality, and guild-selection teleport remain open issues.
- Masterwork durability bonuses disabled initially; copper full-repair cap 32, growth 1.35.
- Starweaver brewing/enchanting balance remains proposed.

## Trade / PL-Hide-Pro
Uploaded Denizen lp2 permission-rebuild script omits shop/trade from public_commands and assigns PL-Hide group permissions to ironsworn/hearthbound/starweavers rather than the legacy blacksmith/trader/enchanter group names used by onboarding. Verify live mappings before editing. Do not run the old bcpermissionsfix blindly: it imports a LuckPerms backup with --replace.

Allow public shop and trade commands in the correct PL-Hide groups and verify blockclubtrade.trade, blockclubtrade.shop.create and blockclubtrade.shop.use; do not grant blockclubtrade.admin to ordinary players. The original potato-count rejection occurred within the trade logic; command whitelisting alone does not explain it. Use the admin-only /shop debug on PlayerName to capture subsequent chest interaction failures.
