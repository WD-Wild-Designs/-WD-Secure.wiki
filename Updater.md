This object updates an existing [WD] Secure panel. It is not the panel.

Object name: **[WD] Secure - Updater 1.5.3**

## How to use it

1. Rez this Updater on the ground in the same region as your panel. **Do not wear it.**
2. You and the panel must be the same owner. Do not deed the panel.
3. Touch the Updater.
4. Pick the panel that needs the update. Tap Help if you want the notecard again.
5. Stay in the region while it works.

## More than one system on the sim

The pick list can show several panels. Each button is that panel's name plus the version it answered with.

Read the version on the button before you tap it.

Pick only the one you want to update.

## Scripts it updates

- WD_Secure_Access.lsl
- WD_Secure_Check.lsl
- WD_Secure_Console.lsl
- WD_Secure_Engine.lsl
- WD_Secure_Options.lsl
- WD_Secure_Text.lsl
- WD_Secure_Version.lsl
- WD_Secure_Visits.lsl

## What objects it deletes and loads the updated version objects

- WD Zone Lo
- WD Zone Hi
- WD Zone Frame
- [WD] Secure: Owner HUD

It does not send random extra files.

## What it does

- Loads those scripts if the panel is old
- Removes stored objects in the scripted prim (markers and HUDs only, not scripts)
- Sends fresh Lo, Hi, Frame, and Owner HUD objects if they are missing
- Lists, zones, and the visitor log stay
- This Updater deletes itself when it is done

If the panel is already current, and it already has markers and the Owner HUD, you get a local line that it is up to date. This Updater still deletes itself.

If it cannot find a panel, the menu still opens. Tap Help. Move the Updater closer. Same region. Same owner.

## What you will see

A short particle stream toward the panel, then Loading lines, then sent Lo / Hi / Frame / HUD lines, then this object is gone. Keep a copy of the Updater in inventory.

**[WD] Secure**

* [Home](Home)
* [Quick Start](Quick-Start)
* [Owner Guide](Owner-Guide)
* [Updater](Updater)
* [Changelog](Changelog)
* [FAQ](FAQ)

Wild Designs