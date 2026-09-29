# Owner Guide

**Short line:** [WD] Secure - Any land. Stays on your parcel. Flyers pass. Strangers leave.

[WD] Secure is parcel security for any Second Life land. It detects the parcel type and locks features that would break that land's rules. The scan never leaves your parcel, so you can take ban lines down and let flyers pass. People who do not belong still get removed.

## 1. What this product is

[WD] Secure works on mainland, private estate, and Linden Home.

Mainland and private estate have no extra product limits. Linden Home locks Send Home, Parcel Ban, Lockdown, and Full Parcel Zone so the unit stays compliant. On every land type the scan stays inside your parcel.

Watch is zones only. Nothing is scanned until at least one zone exists. The scan never leaves this parcel.

It is a security system, not a security orb. It ships pre-assembled.

## 2. What ships in the box

[WD] Secure arrives ready to rez. You do not assemble scripts, markers, or prims.

**Permissions**

* Object / linkset: Modify / Copy / No Transfer
* Scripts: Copy / No Modify / No Transfer
* Menu HUD object inside the unit: Copy / No Modify / Transfer (so Get HUD can give it)

Modify on the object is required so the Updater can load new scripts. Do not deed the unit to a group. Set it to the parcel group only.

**Inside the unit (already installed)**

* Engine, Console, Access, and Check scripts
* WD Zone Lo and WD Zone Hi marker objects
* [WD] Secure: Owner HUD and [WD] Secure: Menu HUD objects

**Also in the product folder**

* [WD] Secure: Owner HUD
* [WD] Secure - Updater (object name includes the release)
* This owner guide as a thin backup. This wiki is the living guide.

Object / chat label: `[WD] Secure` or `[WD] Secure: Feature`

## 3. First setup

1. Rez [WD] Secure on the parcel you own or that your group can eject from.
2. Set the object to the parcel group if the parcel is group-owned. Do not deed it.
3. Touch it. The main menu opens.
4. Open Zones and add at least one zone. Until a zone exists, the system will not watch anyone.
5. You do not need to add yourself. The owner is always a super admin.
6. Arm the system when you are ready.

**Color on the unit body**

* Red = Disarmed
* Green = Armed
* Orange = Armed but this object cannot eject (no parcel / group rights)
* Yellow = Lockdown (mainland and private estate only)

**Hover text version color**

* Green = this unit matches the current release
* Red = an update is available
* White = the unit has not checked yet

## 4. Who can open which menus

**Owner**

Always full control.

**Leader**

Full menus, lists, zones, Update, and Transfer.

**Director**

Arm, Disarm, Lockdown (not on Linden Home), Access, and Get HUD. No Zones. No Options. No Update. No Transfer.

**Visitor**

May stay. No menu. Stays on the list until you remove them.

**Temp Visitor**

May stay until they leave the region. Then the pass is cleared.

**Restricted**

Removed at once. Stays on the script list. On mainland or private estate, Restricted can also be written to the parcel ban list if you turn Land Ban On in Options. Restricted never uses the parcel ban list on Linden Home.

Owner and Leaders can edit the Leader list. Directors can edit Director, Visitor, Temp Visitor, and Restricted.

## 5. Main menu

Touch the system, or wear a HUD on the same region.

Welcome uses your display name.

* Armed: ON or Armed: OFF
* Zones: N [Protected and Secure] or Zones: N [OFF - Zones are NOT secure. Please Arm Your System]

If you are Owner or Leader you also see: Zones, Options, Update, and Transfer.

On mainland / private estate you also see Lockdown status and this note:

> Important: Lockdown is for Emergency Use Only!!!! Do NOT leave it on as it will not allow anyone onto your parcel except those on your list. Use the Arm button instead.

**Buttons depend on your role and land type**

* Zones (Owner / Leader)
* Arm or Disarm
* Lockdown (hidden on Linden Home)
* Access
* Options (Owner / Leader)
* Get HUD (Owner, Leader, Director)
* Update (Owner / Leader)
* Transfer (Owner / Leader)

## 6. Arm, Disarm, Lockdown

**Arm**

The system watches your zones. People who are not allowed get a warning, then they are removed after the warn time.

**Disarm**

Watching for enter / leave can still announce to staff on the parcel. Removal is off.

**Lockdown** (mainland and private estate only)

Emergency griefing defense. Not for daily use. Not available on Linden Home.

How to turn it on:

1. Tap Lockdown.
2. Read the confirm box.
3. Tap Lockdown again to confirm.

What happens:

* The unit turns yellow. Hover says LOCKDOWN.
* Warn time becomes 0. No wait.
* Anyone not on your list is removed at once and added to Restricted.
* If Land Ban is ON, they are also added to the parcel ban list.
* You get a Direct local chat line that Lockdown Mode is enabled.

How to turn it off:

Tap Lockdown again. The system returns to the Arm or Disarm state it had before Lockdown.

Use Arm for normal protection. Use Lockdown only while you are being griefed.

## 7. Options

Owner and Leaders only. The page changes to match the land you are on.

**Shared lines**

* Warn: current seconds [15s minimum]
* Hover Text: ON or OFF
* Orb Visible: ON or OFF
* Estate: Linden Home (on Linden Home, always those two words)
* Estate: the real estate name (mainland / private)

**Linden Home Options also show**

* Remove Mode: Eject only [Linden Home Rule]
* Parcel Ban List: Off [Linden Home Rule]
* Linden Home Rules: Active
* Send Home: Off
* Parcel Ban: Off
* Full Parcel Zone: Off

There is no Send Home toggle, no Land Ban toggle, and no Full Parcel zone on Linden Home. That keeps the product inside Linden Lab rules for Linden Homes.

**Mainland / private Options also show**

* Remove Mode: Eject or Teleport home
* Parcel Ban List: ON or OFF
* Linden Home Rules: Inactive
* Send Home: On or Off
* Parcel Ban: On or Off
* Full Parcel Zone: On

**Buttons**

* Warn +5 / Warn -5 (floor is 15 seconds)
* Use Eject / Use TP Home (not on Linden Home)
* Hover On / Hover Off
* Invisible / Visible (alpha on the Engine prim only)
* Land Ban On / Land Ban Off (not on Linden Home)
* Back

Warn time is how long an unknown person has to leave after the warning IM. Lockdown ignores warn time.

## 8. Zones

Owner and Leaders only.

Watch is zones only and stays on this parcel.

**Zones menu buttons:** Back, Add, List, Rename, Delete.

List, Rename, and Delete print the zone list in local chat as a Direct message to you.

**List**

Prints the list and stays on the Zones menu.

**Delete**

Prints the list. Type the number. Confirm with Delete or Cancel.

**Rename**

Prints the list. Type the number. Type the new name. Parcel zones cannot be renamed. They keep the live parcel name.

**Add**

Opens the Add page.

Add page text:

* Range = A sphere around the system in meters
* Custom Zone = rez two boxes. Move Lo to the lower left, Hi to the upper right, then Save.
* Linden Home: Active [200m max] or Linden Home: Inactive [4096m max]

Add buttons: Back, Range, Custom Zone.

**Range**

Opens size buttons.

* Linden Home sizes: 20, 40, 60, 80, 100, 120, 140, 160, 180, 200 meters. That is the cap.
* Mainland / private sizes: Full Parcel, Custom Size, then 20 through 100.

Full Parcel is mainland / private only. It creates a PARCEL zone for the parcel the system is on.

Custom Size asks you to type a range in meters. Max 4096. The sphere is still clipped to this parcel.

After you pick a size, you name the zone.

**Custom Zone**

Rezzes WD Zone Lo and WD Zone Hi.

Move Lo to the lowest left of the space. Move Hi to the highest right of the space. Touch either box, tap Save, type a name. The pair is sent to the system and the boxes delete themselves.

Same name on a Custom Zone replaces the old box record.

## 9. Access

Directors, Leaders, and the owner can open Access.

First Access page:

* Leader [N] = Full control.
* Director [N] = Arm, lockdown, access only.
* Visitor [N] = May stay, no menu access.
* Temp Visitor [N] = Stay until they leave the region.
* Restricted [N] = Instant remove and ban. Stays on list.

Restricted never uses the parcel ban list on Linden Homes.

Buttons: Leader, Director, Visitor, Temp Visitor, Restricted, Back.

Back on this first Access page returns to Main.

A level page looks like:

`[WD] Secure: Leader [1]`

Press the List button to see the names in local chat.

Buttons: Add Near, Add Key, Remove, List, Back.

**List**

Prints that level in local chat as a Direct message with a profile link and username in square brackets.

**Remove**

1. An intro line prints, then the numbered list.
2. Type the number.
3. Confirm: Remove User Number: [3]?
4. Tap Remove or Cancel.

Local chat then says: `[3] Successfully Removed`

If you remove a Leader or Director, that person also gets an IM.

**Add Near**

Picks someone within 20 m.

**Add Key**

Paste a UUID or a username (Resident names as Firstname Lastname). This path is still the weaker of the two add methods. Add Near and the arrival box are the reliable ways.

## 10. Arrival box

When the system is Armed and someone who is not on any list enters a zone, the owner gets a grid-wide dialog:

`[WD] Secure: Arrival`

Display [username] is not on the roster.

Visitor / Temp Visitor / Restricted

Only the owner gets that dialog.

* Visitor = stay, keep on the list.
* Temp Visitor = stay until they leave the region.
* Restricted = remove now and keep them on Restricted.

The unknown person gets an IM warning with the remaining seconds, unless Lockdown is on (no wait).

## 11. Notices

**Enter / leave**

Direct local chat to Owner, Leaders, and Directors who are on this parcel.

* `[WD] Secure: [Name] has entered [zone].`
* `[WD] Secure: [Name] has left [zone].`

**Region restart**

IM to Owner, Leaders, and Directors, grid-wide, then the scripts reset.

**Warn line**

IM only, to the person who is not allowed.

**Approval / arrival**

Owner dialog, grid-wide.

## 12. Hover text

When Hover is ON the float text shows version, armed state, parcel, zones, region, last restart, FPS, dilation, and avatar count.

Hover color is the version status:

* Green = current
* Red = update available
* White = not checked yet

Hover Off clears the text. Invisible sets the Engine prim alpha to 0. Hover can still show if Hover is ON.

## 13. Linden Home rules

Auto detect is on by default.

On Linden Home the product forces:

* Eject only. No Teleport Home.
* No parcel ban list. Ever.
* No Full Parcel zone.
* No Lockdown button.
* Range cap 200 m.
* Parcel-only scan stays on.

Leave detection on auto.

## 14. Stats

Touch the system and open Options, or touch the HUD and tap Stats.

Stats prints version, region, estate, avatars on the sim, FPS, dilation, last restart, zone count, and Access list counts.

## 15. HUDs

**[WD] Secure: Owner HUD**

Get HUD gives this object to the owner.

**[WD] Secure: Menu HUD**

Get HUD gives this object to Leaders and Directors. Adding a Leader or Director also offers this HUD.

Wear the HUD on the same region as the unit. Touch it. Buttons: Menu, Stats, Close.

Update is not on the HUD. Use the panel Update button.

The HUD does not contain the security scripts.

## 16. Update check

Owner and Leader. Panel button: Update.

The unit reads a public version file and compares it to the release on [Home](Home).

If current, you get Yours, Latest, and Status: Current.

If behind, the owner also gets a clickable shop name and a Load URL box.

If behind, a Leader or Director is asked to tell the owner. They do not get the shop link.

The unit also checks about every 3 hours. Hover turns red when a newer release exists. The owner is told once per new latest version.

## 17. Transfer

Owner and Leader. Panel button: Transfer.

Send Settings copies Access lists, zones, and options to another [WD] Secure unit in this region.

Rules:

* Same owner
* Same region
* The other unit must already be a [WD] Secure unit
* Scripts are not copied
* Each unit keeps its own version

Use this when you buy a second clock or panel and want the same people and zones on it.

Housing is retired. The button name is Transfer.

## 18. Updater

See the [Updater](Updater) page.

Rez it on the ground next to your unit. Do not attach it to update. Lists and zones stay. The Updater deletes itself when it is done.

Same owner only. Do not deed the unit. The unit must be Modify.

## 19. Colors and rights

Body color:

* Red = Disarmed
* Green = Armed
* Yellow = Lockdown
* Orange = Armed, but this object does not have eject rights

Eject works when you own the parcel, or the object is set to the parcel's group and that group can eject.

## 20. What this version does not do

* Add by key / username is present but not the reliable path.
* No region-wide scan. Parcel only.
* Transfer stays on the same region. Same owner.
* No object return.
* Lockdown is not available on Linden Home.

## 21. Quick daily use

1. Add your zones.
2. Add household and regular guests as Visitors.
3. Arm.
4. When a stranger arrives, pick Visitor, Temp Visitor, or Restricted.
5. Use Lockdown only while griefing is happening, then turn it off.
6. Wear the HUD when you are on the region but not next to the unit.
7. Tap Update if hover text turns red.