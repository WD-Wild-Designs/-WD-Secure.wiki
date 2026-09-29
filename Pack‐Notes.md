# Pack notes — [WD] Secure v0.9.0

Creator / pack layout. Buyers do not need this page for daily use.

## Scripts (all v0.9.0)

Unit prim, running:

- WD_Secure_Engine.lsl
- WD_Secure_Console.lsl
- WD_Secure_Access.lsl
- WD_Secure_Check.lsl

Markers: `WD_Secure_Marker.lsl`

Updater: `WD_Secure_Updater.lsl` (running) plus Engine, Console, Access, Check (stopped).  
`WD_Secure_Version` optional and **STOPPED** only.

HUD: `WD_Secure_MenuHUD.lsl`

Do not ship `WD_Secure_UpdateHUD.lsl`.  
Do not run `WD_Secure_Version` on the unit.

## Permissions

- Sold unit / linkset: Modify / Copy / No Transfer
- Scripts: Copy / No Modify / No Transfer
- Menu HUD inside the unit: Copy / No Modify / Transfer
- Do not deed. Group-set only.

## Creator install

Same prim: Engine + Console + Access + Check

Objects in that prim: WD Zone Lo, WD Zone Hi, [WD] Secure: Owner HUD, [WD] Secure: Menu HUD

Updater object: **[WD] Secure - Updater 0.9.0**

Updater contents: Engine, Console, Access, Check (stopped), Lo, Hi, both HUDs, notecard [WD] Secure - Updater Read Me

## Known limits in 0.9.0

- Add by key / username is the weaker add path. Use Add Near or the arrival box.
- `/77 menu` reaches 20 m. Use the HUD for the rest of the region.
- Housing cannot leave the region.
- Console Stats `WD_VER` string still reads 0.8.7 in this drop. Hover and Check use 0.9.0.

## Version check file

The live unit reads the public version file in this repository (`wd-secure-version.txt`). Keep that file on `main`. Do not put scripts or buyer docs in that file.