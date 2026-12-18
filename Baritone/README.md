# Baritone (AFK Proxy add-on)

Runs a real Minecraft client with Baritone for each account you pick, with no window to look at. Each client joins AFK Proxy's viewer and plays its bot, so the bot keeps its own login and proxy. When Baritone is done, the bot goes back to its AFK script, stays where it is, or waits at a spot first.

## Download
- `baritone-addon.jar`

## Needs
- AFK Proxy 2026.12.16 or newer
- The Modrinth app with **Minecraft 26.2** and Fabric installed
- The **Baritone Fork** jar (in Discord Releases). Put it in `addons\Baritone` (make that folder), or set its path in the tab's **Setup**.
- Fabric API: found by itself in your Modrinth profiles, or put it in `addons\Baritone` too.

## How to use
1. Open the **Baritone** tab and check **Setup** (Java, Minecraft, jars are found by themselves when left blank).
2. Press **Start** on the accounts you want. Each one gets its own client with no window.
3. Tick accounts and use **Send to ticked** to give them Baritone commands.
4. Pick what each bot does when Baritone finishes: back to its AFK script, stay, or wait at a spot first.

## Install
1. Put the jar in the **addons** folder in your AFK Proxy folder.
2. Restart AFK Proxy.
