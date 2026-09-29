# Updater — [WD] Secure v0.9.0

Object name: **[WD] Secure - Updater 0.9.0**

This object updates an existing [WD] Secure unit. It is not the security system.

## How to use it

1. Rez this Updater on the ground in the same region as your unit. **Do not wear it.**
2. You and the unit must be the same owner. Do not deed the unit.
3. Touch the Updater.
4. Pick the unit that needs the update. Tap Help if you want this notecard again.
5. Stay in the region while it works.

## More than one system on the sim

The pick list can show several units. Each button is that unit's name plus the version it answered with, for example `Wall Clock 0.9.0`.

Read the version on the button before you tap it. That is the version installed on that system right now.

Pick only the one you want to update. The others are left alone.

## What it loads

- WD_Secure_Engine
- WD_Secure_Console
- WD_Secure_Access
- WD_Secure_Check
- WD_Secure_Version only if present, and it is loaded stopped

## What it gives if those objects are in this Updater

- WD Zone Lo
- WD Zone Hi
- [WD] Secure: Owner HUD
- [WD] Secure: Menu HUD

It does not send random extra files. Only the names above.

## What it does

- Loads those scripts if the version is old
- Removes stored objects in the scripted prim (markers and HUDs only, not scripts)
- Sends fresh Lo, Hi, and HUD objects
- Lists and zones stay
- This Updater deletes itself when it is done

If the unit is already current, you get a Direct line that it is up to date. This Updater still deletes itself.

If it cannot find a unit, the menu still opens. Tap Help for this notecard. Stand closer. Same region. Same owner. The unit must have Engine in it so it can answer.

## What you will see

A short particle stream toward the unit, then Loading lines, then sent Lo / Hi / HUD lines, then this object is gone. Keep a copy of the Updater in inventory.