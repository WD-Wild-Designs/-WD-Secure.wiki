This object updates an existing [WD] Secure unit. It is not the security system.

The object name includes the script set it carries, for example **[WD] Secure - Updater 0.9.2**.

## How to use it

1. Rez this Updater on the ground in the same region as your unit. **Do not wear it.**
2. You and the unit must be the same owner. Do not deed the unit.
3. Touch the Updater.
4. Pick the unit that needs the update. Tap Help if you want the notecard again.
5. Stay in the region while it works.

## More than one system on the sim

The pick list can show several units. Each button is that unit's name plus the version it answered with.

Read the version on the button before you tap it.

Pick only the one you want to update.

## What it loads

* WD_Secure_Engine
* WD_Secure_Console
* WD_Secure_Access
* WD_Secure_Check

It does not load Version. It does not send a staff HUD.

## What it gives if those objects are in this Updater

* WD Zone Lo
* WD Zone Hi
* [WD] Secure: Owner HUD

It does not send random extra files.

## What it does

* Loads those scripts if the unit is old
* Removes stored objects in the scripted prim (markers and HUDs only, not scripts)
* Sends fresh Lo, Hi, and Owner HUD objects if they are missing
* Lists and zones stay
* This Updater deletes itself when it is done

If the unit is already current, and it already has markers and the Owner HUD, you get a local line that it is up to date. This Updater still deletes itself.

If it cannot find a unit, the menu still opens. Tap Help. Move the Updater closer. Same region. Same owner. The unit must have Engine in it so it can answer.

If you see "trying to illegally load script", the unit object must be Modify. Scripts stay Copy / No Modify / No Transfer.

## What you will see

A short particle stream toward the unit, then Loading lines, then sent Lo / Hi / HUD lines, then this object is gone. Keep a copy of the Updater in inventory.