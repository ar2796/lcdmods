```
  +==========================================================+
  |    |_ ( |)   |\/| 0 |) 5      // f4br1c 3d1710n //        |
  +==========================================================+
```

# lcdmods

Fabric mods for Minecraft Java Edition **26.3** and **26.4**.

## Download

Pick the folder for your Minecraft version and put the `.jar` files in your `mods` folder.
You also need **Fabric Loader** and **Fabric API**.

| Folder | For |
|---|---|
| [`mods/26.4/`](mods/26.4/) | Minecraft 26.4 |
| [`mods/26.3/`](mods/26.3/) | Minecraft 26.3 |
| [`mods/optimized-26.3/`](mods/optimized-26.3/) | Minecraft 26.3 on slower computers. Lighter on the CPU and GPU, fully compatible with the normal set (same blocks and items). |

## The mods

| Mod | What it adds |
|---|---|
| **Road Builder** | Drivable road pavers (Lane, Road and State Route builders), a Trail Builder, Grass and Concrete layers, and a Bulldozer. Right-click or `O` turns a machine on or off. |
| **Power Lines** | 15-block-tall power poles you place in one click, and wires to hang between them. |
| **Street Lights** | Street lights, metal and striped poles, pole bases, traffic lights and gas pumps. |
| **Blocky Vehicles** | Cars, trucks, motorcycles, ATVs, boats and more. Right-click to ride, W/S to drive. |
| **US Route Signs** | US route shield signs. Right-click with an empty hand to set the number. |
| **Lawnmower** | A walk-behind lawnmower that cuts grass and ferns. |
| **Wool Garage** | Glowing wool and carpet, and colorable garage doors. |
| **Bedrock Building** | Bedrock-style building: hold to keep placing, and reach-around bridging. |
| **Homes** | Type `/home` for a menu: set a home where you stand, click one to teleport to it. Up to 5 per player. Only the host needs it. |
| **Town Money** | Dollars and stores for your world: a side panel with your money and time played, pay for playing, `/pay`, `/balance` (or `/bal`, for anyone), `/sell`, a government bank run with `/adminmoney`, and cash registers with real-life prices. Players agree to a fair play promise the first time they join, items taken from creative mode can't be sold, and the bank admin can give a 1 day ban for trying. Set the bank admin in `config/townmoney.properties` before they first join, and your stores in `config/townmoney-stores.txt`. Everyone who joins needs it. |

## Checking a download

[`lists/`](lists/) has one list per folder, with each file's name, size and SHA-256 checksum. You
can check a file with:

```powershell
Get-FileHash .\road-builder-1.5.0.jar -Algorithm SHA256
```

See [`CHANGELOG.md`](CHANGELOG.md) for what changed in each release.

## License

All rights reserved. You're welcome to download and play with these mods. Please don't re-upload
them elsewhere. Link to this repo instead.
