# Supported games

| Game | Configuration ID | GameBanana browsing | Full Install |
| --- | --- | --- | --- |
| DELTARUNE | `deltarune` | Yes | No |
| DELTARUNEdemo | `deltarunedemo` | No | Yes |
| UNDERTALE | `undertale` | Yes | No |
| UNDERTALE Yellow | `undertaleyellow` | Yes | Yes |
| Pizza Tower | `pizzatower` | Yes | No |
| Sugary Spire | `sugaryspire` | Yes | Yes |
| FRICKBEARS3 | `frickbears3` | Yes | Yes |

**Full Install** downloads a game package where that feature is available. It is disabled on macOS. See [Full Install](full-install.md) for its requirements.

DELTARUNE exposes Main Menu and Chapter 1 through Chapter 5 sections. A section appears in G3M's interface independently of whether its files exist in your installation. Select only sections available in the installed game.

Other built-in games use one mod section. [Custom games](custom-games.md) also use one section and can provide optional Steam and GameBanana IDs.

## FRICKBEARS3 guards, skins and offices

G3M installs these without Manual installation, from a download or from an archive or folder dropped into G3M. One archive can hold several, inside other folders and next to a readme or pictures.

| Content | Folder in the game's data folder | How G3M recognizes it |
| --- | --- | --- |
| Night guard | `addons/<Name>/` | The guard's pictures and dialogue, such as `portrait.png`, `silhouette.png` and `extras_info.txt`. The folder name is the guard's name in the game |
| Animatronic skin | `skins/<NN>_<Name>/` | A name that starts with the animatronic's number, `01_` to `91_` (`100_` to `201_` for mods that add animatronics), with `sprites`, `sounds`, `data.txt` or `dialogue.txt` inside |
| Office | `offices/<Name>/` | Office pictures such as `wall_front.png`, `fan_off.png` or `cameras/` |

An archive that also has other files (a data file, a patch, a program), a folder the game would not read, or several variants of one folder goes to [Manual installation](../mods/importing.md). Set the data folder in **Settings > Game**.

Use [Game Manager](game-manager.md) to show, hide, and reorder entries. Configure installation paths separately in **Settings > Game**.
