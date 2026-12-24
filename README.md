# Model eXplorer

Public Windows downloads of [Model eXplorer](https://github.com/elginjiggetts/Model-eXplorer/releases).

## Latest release: v1.9.2

**[Download the one-click installer (Model_eXplorer_Setup.exe)](https://github.com/elginjiggetts/Model-eXplorer/releases/latest/download/Model_eXplorer_Setup.exe)** (811,520 bytes)

Run it and it downloads everything, installs Model eXplorer, and adds Start menu and Desktop shortcuts. No 7-Zip needed. Windows may show a blue "Windows protected your PC" screen because the installer is not code-signed: click **More info**, then **Run anyway**.

**Release page:** https://github.com/elginjiggetts/Model-eXplorer/releases/tag/v1.9.2

### Manual download (split parts)

The build is split into 7 parts because of GitHub's 2 GB per-file limit (12,113,407,770 bytes, about 12.1 GB in total). Download **every part** (and optionally `SHA256SUMS.txt`) into the same folder:

- [Model_eXplorer_v1.9.2.7z.001](https://github.com/elginjiggetts/Model-eXplorer/releases/download/v1.9.2/Model_eXplorer_v1.9.2.7z.001) (1,992,294,400 bytes)
- [Model_eXplorer_v1.9.2.7z.002](https://github.com/elginjiggetts/Model-eXplorer/releases/download/v1.9.2/Model_eXplorer_v1.9.2.7z.002) (1,992,294,400 bytes)
- [Model_eXplorer_v1.9.2.7z.003](https://github.com/elginjiggetts/Model-eXplorer/releases/download/v1.9.2/Model_eXplorer_v1.9.2.7z.003) (1,992,294,400 bytes)
- [Model_eXplorer_v1.9.2.7z.004](https://github.com/elginjiggetts/Model-eXplorer/releases/download/v1.9.2/Model_eXplorer_v1.9.2.7z.004) (1,992,294,400 bytes)
- [Model_eXplorer_v1.9.2.7z.005](https://github.com/elginjiggetts/Model-eXplorer/releases/download/v1.9.2/Model_eXplorer_v1.9.2.7z.005) (1,992,294,400 bytes)
- [Model_eXplorer_v1.9.2.7z.006](https://github.com/elginjiggetts/Model-eXplorer/releases/download/v1.9.2/Model_eXplorer_v1.9.2.7z.006) (1,992,294,400 bytes)
- [Model_eXplorer_v1.9.2.7z.007](https://github.com/elginjiggetts/Model-eXplorer/releases/download/v1.9.2/Model_eXplorer_v1.9.2.7z.007) (159,641,370 bytes)
- [SHA256SUMS.txt](https://github.com/elginjiggetts/Model-eXplorer/releases/download/v1.9.2/SHA256SUMS.txt)

### Extract and run

1. Install [7-Zip](https://www.7-zip.org/) (or WinRAR) if you do not already have it.
2. Keep all seven parts in the same folder. Do not rename them.
3. Right-click `Model_eXplorer_v1.9.2.7z.001` and choose **7-Zip -> Extract Here** (or run `7z x Model_eXplorer_v1.9.2.7z.001`).
4. Run `Windows\Model_eXplorer_v1.9.2.exe`.

### SHA256 checksums

```
343f931d223cea59e5e721243148911658e7b739e79e9bc3a394b38c3110af6d  Model_eXplorer_v1.9.2.7z.001
8aaf0b1b334acba40f5888e51712fb7602a2137831c7faa61b3881ee66c1dc21  Model_eXplorer_v1.9.2.7z.002
533c3a6dc59001d883deeba241a2f71b38b08d715e479ed4945fe236ec84bc6f  Model_eXplorer_v1.9.2.7z.003
5f571950fa59feaff097a4b1eeac0ece9545fc8f6f517597bf7a3cfb5b67be46  Model_eXplorer_v1.9.2.7z.004
cfe32e229ffdc14b7be7323bd2f3b59cc94c7e8c2a393fb3d092038bac622f0f  Model_eXplorer_v1.9.2.7z.005
5819f241c900d5187fed8f0ad394c321396dea30c363dc0209eec56a1a6a4917  Model_eXplorer_v1.9.2.7z.006
255ea1ef0ff941ba109a2cc3f6875598ffeb3eca7209f8bdfa5151352f2c4489  Model_eXplorer_v1.9.2.7z.007
```

## What's new in v1.9.2 (since v1.9.1)

### Combat, Health & Defense
- **Health Bars & 5-Second Knockouts:** Every player now has a `100 / 100` Play Mode health bar at top-center, plus floating overhead health bars on remote players and nearby/damaged NPCs. Punches (`F1`/`F2`, 18 HP) and kicks (`F3`/`F4`, 25 HP) trigger directional got-hit reactions; at 0 HP the character is knocked out and stays down for 5 seconds before standing back up at full health with brief immunity.
- **Block & Dodge:** Hold **F5** (or click **Block [F5]**) to raise a boxing guard that blocks incoming punches and kicks for 0 damage; press **F10** (or click **Dodge [F10]**) to sidestep/duck with invulnerability frames. Both sync across players in multiplayer.
- **Knockout Drops:** Knocked-out characters automatically drop all equipped accessories (Right Hand, Left Hand, Head) and any held basketball onto the ground where any player can pick them up.

### Accessories & Live Drop/Pickup
- **Live Play Mode Drop & Pick Up:** Press **F12** (or click **Accessories [F12]**) to drop any equipped accessory onto the ground; walk within 2.4 m and press **F** (or click **Pick Up**) to pick up your own or another player's dropped accessory (Host/Join multiplayer synced).
- **Placement, Saved Defaults & Favorites:** Adjust Move, Rotate, and Scale in Edit Mode and Choose Character, with **Save Default**, **Set Standard (All)**, **★ Saved** favorites, and **Reset / Factory / Clear Default** saved to `Documents\ModelExplorer\accessory_defaults.json`.
- **Full-Detail Accessory Meshes & PBR Materials:** Rebuilt full-detail meshes for Headphones, Champagne Bottle (all 5 material slots), and Purse with strap.

### Play Mode Action Picker & Greetings
- **Proximity Action Picker:** Compact on-screen action card that appears automatically when you walk near another character, vehicle, seat, basketball, or hoop. Hold **Alt** to unlock the cursor and click buttons, or use the shown hotkeys.
- **Action Suggestions Toggle:** Turn the proximity action picker and nearby Help Up prompt on or off anytime in **Options -> General -> Display** (on by default, persisted in `ui_prefs.json`).
- **Synchronized Greetings:** Tap **U** to replay your last greeting or hold **U + 1–5** (Fist Bump, Handshake, High Five, Dap Up, Dap & Shoulder Bump) across Meshy characters, with reliable physical-key fallback.

### Basketball Dribbling
- **Switch Hand (`Q`):** Swap between right-hand and left-hand dribbling.
- **Directional Crossover (`K`):** Cross right-to-left or left-to-right and continue dribbling with the other hand.
- **Between the Legs (`Z`):** Toggle continuous back-and-forth between-the-legs dribbling across UE, Mixamo, Meshy, and MetaHuman rigs.

### Characters, Vehicles, Level & Stability
- **Character Scale Adjuster:** Resize characters directly on Choose Character (saved to `player_char_scales.json`).
- **Respawn:** Press **M** to respawn your character.
- **Mixamo Sitting:** Mixamo characters can now sit.
- **Vehicles:** Added the **NYC Ambulance**, and you can now drive any placed car.
- **Character Rig Fixes & Retargeted Clips:** Rig fixes for Goon, Kim, Cease, Suge, and Meshy characters, plus 66 retargeted animation clips.
- **Quad Recording Studios:** Open elevator bank (6 cabs) with finished walls.
- **Input Fixes:** Fixed **U** greeting and **Alt+Click** cursor/click input.
- **Stability:** Fixed a crash on exit.

See the [v1.9.2 release notes](https://github.com/elginjiggetts/Model-eXplorer/releases/tag/v1.9.2) for details.

## Earlier releases

- [v1.9.1](https://github.com/elginjiggetts/Model-eXplorer/releases/tag/v1.9.1)
- [v1.8.6](https://github.com/elginjiggetts/Model-eXplorer/releases/tag/v1.8.6)
- [v1.8.5b](https://github.com/elginjiggetts/Model-eXplorer/releases/tag/v1.8.5b)
- [v1.8.4](https://github.com/elginjiggetts/Model-eXplorer/releases/tag/v1.8.4)
- [v1.8.2](https://github.com/elginjiggetts/Model-eXplorer/releases/tag/v1.8.2)
- [v1.8](https://github.com/elginjiggetts/Model-eXplorer/releases/tag/v1.8)
- [v1.7.1](https://github.com/elginjiggetts/Model-eXplorer/releases/tag/v1.7.1)
- [v1.6.1](https://github.com/elginjiggetts/Model-eXplorer/releases/tag/v1.6.1)
- [v1.5.7](https://github.com/elginjiggetts/Model-eXplorer/releases/tag/v1.5.7)
- [v1.5.1](https://github.com/elginjiggetts/Model-eXplorer/releases/tag/v1.5.1)
- [v1.4](https://github.com/elginjiggetts/Model-eXplorer/releases/tag/v1.4)
