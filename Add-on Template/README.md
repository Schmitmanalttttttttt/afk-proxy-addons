# Add-on Template (for AFK Proxy)

For people who write Java: a working add-on to copy and change. It adds a script to the AFK scripts tab (sends a command every N seconds) and a tab of its own (a counter and a button).

## Download
- `addon-template.zip` (source code, not a ready add-on)

## Needs
- A Java 21 JDK
- AFK Proxy (you build against its `app\lib` folder)

## How to use
1. Unzip it and read its `README.md`.
2. Rename the package, class, `id()` and `name()`, then change the script and the tab.
3. Build with `build.bat "<your AFK Proxy folder>\app\lib"`. The jar lands in `build\`.
4. Put your jar in AFK Proxy's **addons** folder and restart AFK Proxy.
