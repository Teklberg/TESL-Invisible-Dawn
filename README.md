# TESL: Invisible Dawn

TESL: Invisible Dawn brings offline play and Private Duel with Steam friends to the Windows edition of *The Elder Scrolls: Legends*. You need your own installed Steam copy of the game. Both players need to sign in to Steam to play a Private Duel together.

## Install on Windows

1. Close *The Elder Scrolls: Legends*. In the Steam library, right-click the game and choose **Manage → Browse local files**. This opens the folder containing `The Elder Scrolls Legends.exe`.
2. Download `TESL-Invisible-Dawn-Launcher.exe` from the latest release. Put it beside `The Elder Scrolls Legends.exe`, or run it from another folder and select the game installation. [Latest release](https://github.com/Teklberg/TESL-Invisible-Dawn/releases/latest)
3. Run the launcher. It verifies signed updates, installs new files, and can remove obsolete mod files identified by the update. It leaves `.offline-user-data` alone. If the update check fails, you can still play an installed copy offline. On a new profile, follow the onboarding prompts to reach the main menu.

The signed manifest verifies update files. Windows Authenticode is separate, and this launcher has no Authenticode signature.

For a manual install, download the full `TESL-Private-Duel-Preview14-with-BepInEx.zip` Friends archive from the same release. Check its SHA-256 against the published checksum, extract the ZIP beside the game executable with its folder structure intact, and open the game executable. Keep the existing `.offline-user-data` folder to preserve saved decks and progress. The compact update ZIP upgrades an existing Friends installation from Preview 6–13. The release notes also explain how to make an updated copy of an older Friends ZIP. [Release notes](https://github.com/Teklberg/TESL-Invisible-Dawn/releases/latest)

## Play or watch a Private Duel

- Click the bottom-left **Social** icon from the main menu, Collection, or a duel to open the original Friends panel. It shows verified mod users and Steam friends you added to Social. To find a Steam friend, click the yellow **Add Friend** button. In **Friend Search**, type their Steam display name in **Enter a Steam Username**, click **OK**, select a result, and click **Accept**. This saves them to the local list for your Steam account. A friend who has yet to run the mod appears as **Unverified**.
- To play, select a friend who is playing TESL and click the crossed-swords **Invite** button. Your friend can accept from the in-game notification or Social. Each player then chooses a deck. The host's game randomly assigns the first turn, with a 50% chance for either player in each duel, including rematches.
- Social shows a version advisory when it detects another preview. Compatible previews can still connect. Use the same preview if you have trouble connecting.
- To watch, click the gold eye **Spectate** button next to a Steam friend in an ongoing Private Duel. Friendship with either player is enough. Both players are notified when you join. You watch both players on the original animated TESL board. Open the gear menu and choose **Leave Spectator Mode** to exit.
- Spectators can see both hands by default. Under the Friends list, above the three bottom buttons, choose **Hide my hand from everyone** or **Hide my hand from non-friends**. Each setting applies to your own hand. A hidden hand shows the original card backs.
- To remove a manually added friend from your local list, select them and click the minus button.

## Attribution and licenses

Required Notice: Copyright (c) 2026 ArchAngelAries and contributors (TESL: Everlasting). Free software for noncommercial use; it may not be sold. Source: the official TESL: Everlasting repository. [TESL: Everlasting](https://github.com/ArchAngelAries/tesl-everlasting)

The Friends archive includes `LICENSE`, `NOTICE.md` and `CREDITS.md`, license notices for BepInEx, HarmonyX, MonoMod, Mono.Cecil and Unity Doorstop, and the Unity Doorstop source archive. The original card rule data was recovered and published by crow2cr0w, and the UESP editors supplied reference material. [tesl-offline](https://github.com/crow2cr0w/tesl-offline) · [UESP Legends](https://en.uesp.net/wiki/Legends:Legends)

*The Elder Scrolls: Legends* was developed by Dire Wolf Digital and Sparkypants Studios and published by Bethesda Softworks. TESL: Invisible Dawn is an unofficial fan project. The original game and its assets belong to their respective owners.
