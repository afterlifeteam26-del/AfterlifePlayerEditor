# Afterlife Player Editor V5.0.0
## Installation & User Guide

**Developed by Afterlife Team**

Afterlife Player Editor is a Windows application designed to manage SCUM player skills and attributes through an independent server-side Bridge and secure SFTP communication.

## 1. Requirements

- Windows 10 or Windows 11, 64-bit.
- SCUM dedicated server.
- Compatible UE4SS installation.
- Afterlife Bridge V1.0.1.
- SFTP access to the server.
- Configured elevated administrator.
- Administrator connected in-game during live assignments.

## 2. Installing the Editor

1. Download the latest release from the official GitHub repository.
2. Run the Windows installer once available.
3. Follow the installation instructions.
4. Launch Afterlife Player Editor from the desktop or Start menu.

## 3. Installing the Bridge

1. Stop your SCUM server.
2. Connect to your server using SFTP.
3. Navigate to:

   `SCUM/Binaries/Win64/Mods/`

4. Upload the `AfterlifeBridgeStandalone` folder.
5. Open `mods.txt` and add:

   `AfterlifeBridgeStandalone : 1`

6. Configure the Bridge's authorized administrator according to its included installation instructions.
7. Start your server.

Existing compatible Bridge V1.0.1 installations do not need to be replaced.

## 4. Connecting to Your Server

1. Open Afterlife Player Editor.
2. Select **Connections**.
3. Enter your SFTP host, port, username and password.
4. Enter the remote Bridge path:

   `/SCUM/Binaries/Win64/Mods/AfterlifeBridgeStandalone`

5. Enable Remember Password if desired.
6. Select **Connect**.

The footer will display **Connected · Ready** once the connection is established.

The remote path may differ depending on your hosting provider.

## 5. Selecting a Player

1. Open **Player Editor**.
2. Refresh the online player list if necessary.
3. Select the desired player.
4. Click **Refresh Player** to retrieve their current skills and attributes.

Player data is refreshed manually to prevent interruptions while editing.

## 6. Editing Attributes

Adjust the sliders to the desired values.

| Attribute | Minimum | Maximum |
|---|---:|---:|
| Strength | 1.0 | 8.0 |
| Constitution | 1.0 | 5.0 |
| Dexterity | 1.0 | 5.0 |
| Intelligence | 1.0 | 5.0 |

- **Max Attribute:** Sets an individual attribute to its maximum.
- **Max All Attributes:** Sets all four target attributes to their maximum.
- **Reset:** Restores the staged attribute values.
- **Apply Attributes:** Confirms and submits the changes.

The Editor verifies the resulting server values before reporting success.

## 7. Editing Skills

1. Select one or more skills.
2. Choose the desired skill level.
3. Enter the target XP.
4. Click **Apply to Selected**.
5. Confirm the changes.

### Skill Levels

| Level | Description |
|---|---|
| 0 | None |
| 1 | Basic |
| 2 | Medium |
| 3 | Advanced |
| Advanced+ | Advanced with 10,000,000 XP |

The maximum attainable skill XP depends on the player's attributes and game-enforced limits.

### Selecting Multiple Skills

- **Ctrl + Click:** Select individual skills.
- **Shift + Click:** Select a range of skills.
- **Ctrl + A:** Select all skills in the focused table.

### Maximum Skill Controls

- **Max Skill:** Maximizes selected skills according to the player's current attributes.
- **Max All Skills:** Maximizes all skills according to the player's current attributes.
- **Max Entire Player:** Maximizes attributes before assigning maximum skills.

Adaptive skill limits are provisional and remain subject to server verification.

## 8. Resetting a Player

1. Select the player.
2. Click **Reset Player**.
3. Review and confirm the operation.

Reset Player assigns:

- All 23 skill levels to zero.
- All skill XP to zero.
- All four attributes to 1.0.

**Warning:** This removes existing skill and attribute progression. It does not delete the player's character, inventory or save file. A failed operation may leave partial changes.

## 9. Operation Status

The application footer displays connection and operation information.

Examples:

- Connected · Ready
- Refreshing player...
- Applying skills...
- Skills verified
- Attributes verified
- Resetting player...
- Reset verified
- Disconnected

Successful operation messages remain visible for approximately five seconds before returning to the connection status. Errors remain visible until resolved.

## 10. Updates

Open **Settings** to access update controls.

- View the installed version.
- Check for available updates.
- View release notes.
- Manage automatic update checks.
- Access supported rollback functionality.

Official updates are distributed through GitHub Releases.

Automatic installation currently supports compatible source-launcher installations. Compiled Windows installations require manual updates until executable update support is completed.

## 11. Diagnostics

Diagnostic information is available within Settings.

1. Open **Settings**.
2. Locate the diagnostic area.
3. Select **Export Diagnostics**.
4. Choose where to save the diagnostic archive.

Automatic diagnostic file creation is disabled. Essential write-safety records remain enabled.

## 12. Troubleshooting

### Unable to Connect

- Verify your SFTP credentials.
- Confirm the server address and SFTP port.
- Check the remote Bridge path.
- Ensure the server is running.

### Players Not Appearing

- Refresh the online player list.
- Confirm the player is connected.
- Verify the Bridge is loaded.

### Changes Not Applying

- Confirm the authorized administrator is online.
- Verify elevated administrator permissions.
- Check the player's attribute limitations.
- Review the diagnostic area.

### Write Safety Lock

Refresh the original target player to reconcile the previous operation. Do not bypass the safety lock or repeatedly submit an unverified assignment.

### Bridge Not Responding

- Verify the Bridge installation.
- Check the `mods.txt` entry.
- Confirm UE4SS compatibility.
- Review the server logs.

## 13. Safety and Compatibility

Afterlife Player Editor does not require:

- SSA Bridge.
- WhalleyBot.
- RCON.
- Direct database editing.

The application uses direct assignments and server snapshot verification to protect player progression.

Editor-only updates do not require a server restart when the installed Bridge remains compatible.

## 14. Official Releases

GitHub:
https://github.com/afterlifeteam26-del/AfterlifePlayerEditor

Download releases only from the official repository.

---

**Afterlife Player Editor V5.0.0**

© 2026 Afterlife Team. All rights reserved.
