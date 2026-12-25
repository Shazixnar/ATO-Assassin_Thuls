# 1.0.9 - 2026-12-19

Fixed Silent Fang's level-5 bonus so its limit is 6 uses per turn, or 8 with Venomshadow, without accumulating across triggers. Reset Shadow Execution at the start of each combat.

# 1.0.8

Ported to Across the Obelisk 1.8: rebuilt against the 1.8 assembly. `Character.IndirectDamage` gained a
`bool ignoreBlock` parameter, so binaries built for 1.7.x fail to resolve the method at runtime
(`MissingMethodException`, the battle then stalls on turn 1 with no cards drawn). No behaviour changes.
Updated dependencies to Obeliskial Essentials 2.0.5 and Obeliskial Content 1.7.11.

# 1.0.7

Updated dependencies to Obeliskial Essentials 2.0.5 and Obeliskial Content 1.7.9.

# 1.0.6

Repackaged with the latest build of the DLL. The archive uploaded previously still contained an outdated DLL, so this release simply ships the correct one. Mod content is unchanged.

# 1.0.5

Update for the current game version (2026.11.26).

# 1.0.4

Fix a bug about **Venomshadow** and change the behave and sound of **Nick**.

# 1.0.3

Fix a bug.

# 1.0.2

Update for new game version.

# 1.0.1

Fix two bugs. One causes your team won't dealt by poison. Another one is when you use Skill card to draw cards and use the boon, you will lose Stealth.

# 1.0.0

Initial release.