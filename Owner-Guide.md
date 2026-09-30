# [WD] Secure Owner Guide

[WD] Secure watches land you own. It can tell if you are on mainland, a private estate, or Linden Home. It turns off tools that would break that land's rules.

The scan stays on your parcel. You can take ban lines down. Flyers can pass over. People who do not belong still get a warning, then they are sent away.

It only watches zones you add. Until you add a zone, it does not watch anyone.

A fresh approach to security in Second Life. Security Panels by Wild Designs.

Panels are made to look like decor, so they can sit in a home or yard and still watch the land.

It comes ready to rez.

## 1. What this product is

On mainland and private estate, every tool is available.

On Linden Home it locks:

* Send Home
* Parcel Ban
* Lockdown
* Full Parcel zone
* New zones between 400 m and 2000 m

Watch also ignores that height band on Linden Home.

## 2. What is in the box

The panel is ready to rez. You do not put scripts together.

**Permissions**

* Panel / linkset: Modify / Copy / No Transfer
* Scripts: Copy / No Modify / No Transfer
* Owner HUD: Copy / No Modify / No Transfer

Do not deed the unit to a group. Set it to the parcel group only.

**Already inside the unit**

* Engine, Console, Access, and Check scripts
* WD Zone Lo and WD Zone Hi
* [WD] Secure: Owner HUD

**Also in the product folder**

* [WD] Secure: Owner HUD
* [WD] Secure - Updater
* This guide as a thin backup. This wiki is the living guide.

Chat label: `[WD] Secure` or `[WD] Secure: Feature`

There is no Staff HUD. Owner HUD only.

## 3. First setup

1. Rez [WD] Secure on land you own, or land your group can eject from.
2. If the parcel is group owned, set the object to that group. Do not deed it.
3. Touch it. The main menu opens.
4. Open Zones and add at least one zone.
5. You do not add yourself. The owner is always in charge.
6. Tap Arm when you are ready.

**Panel color**

* Red = Disarmed
* Green = Armed
* Orange = Armed, but this object cannot eject
* Yellow = Lockdown (mainland and private estate only)

**Hover color**

* Green = this unit is current
* Red = an update is ready
* White = it has not checked yet

On first rez you also get a short Quick Start note in local chat.

## 4. Who can use which menus

**Owner**

Every menu. Get HUD.

**Leader**

Zones, Options, Access, Arm, Disarm, Lockdown (not Linden Home), Update, Transfer, Stats. No HUD.

**Director**

Arm, Disarm, Lockdown (not Linden Home), Access, Stats. No Zones. No Options. No Update. No Transfer. No HUD.

**Visitor**

May stay. No menu. Stays until you remove them.

**Temp Visitor**

May stay until midnight SLT. They can leave and come back that same day. Remove them under Access if you want them gone sooner.

**Restricted**

Sent away at once. Stays on the list. On mainland or private estate they can also go on the parcel ban list if Land Ban is On. Restricted never uses the parcel ban list on Linden Home.

Only the owner and Leaders can edit the Leader list. Directors can edit Director, Visitor, Temp Visitor, and Restricted.

## 5. Main menu

Touch the panel, or wear the Owner HUD on the same region.

The welcome line uses your display name.

You will see:

* Armed: ON or Armed: OFF
* Zones: N [Secured] or Zones: N [Not Secure!]

Help lines are short so the first touch does not overflow.

**Buttons you may see**

* Zones (Owner / Leader)
* Arm or Disarm
* Lockdown (hidden on Linden Home)
* Access
* Options (Owner / Leader)
* Get HUD (owner only)
* Stats (Owner, Leader, Director)
* Update (Owner / Leader)
* Transfer (Owner / Leader)

Short help on the menu:

* Update: Check for a newer version.
* Transfer: Copy zones and lists to another panel.
* Options: Warn, hover, visible, remove mode.
* Get HUD: Owner Menu HUD
* Stats: Version, region, zones, lists.
* Zones: Add, list, rename, delete.
* Arm: Turn the system on.
* Disarm: Turn the system off.
* Lockdown: Emergency only.
* Access: List, add, or remove members.

## 6. Arm, Disarm, Lockdown

**Arm**

The system watches your zones. A person who is not allowed gets a warning IM. After the warn time they are sent away.

**Disarm**

Enter and leave notes can still print to staff on the parcel. Removal is off.

**Lockdown** (mainland and private estate only)

This is for griefing. Not for daily use. Not on Linden Home.

1. Tap Lockdown.
2. Read the confirm box.
3. Tap Lockdown again.

What happens:

* The panel turns yellow.
* There is no wait.
* Anyone not on your list is sent away and added to Restricted.
* If Land Ban is On, they also go on the parcel ban list.

Tap Lockdown again to go back to the Arm or Disarm state you had before.

Use Arm for normal days.

## 7. Options

Owner and Leaders only. The page changes to match the land.

**Shared lines**

* Warn: current seconds [15s minimum]
* Hover Text: ON or OFF
* Orb Visible: ON or OFF (shows or hides the panel body)
* Estate name, or the words Linden Home

**Linden Home also shows locked**

* Remove Mode: Eject only
* Parcel Ban List: Off
* Send Home: Off
* Full Parcel Zone: Off

**Mainland / private also shows**

* Remove Mode: Eject or Teleport home
* Parcel Ban List: ON or OFF
* Send Home: On or Off
* Full Parcel Zone: On

**Buttons**

* Warn +5 / Warn -5 (floor is 15 seconds)
* Use Eject / Use TP Home (not on Linden Home)
* Hover On / Hover Off
* Invisible / Visible
* Land Ban On / Land Ban Off (not on Linden Home)
* Back

Warn time is how long a stranger has after the warning IM. Lockdown ignores warn time.

## 8. Zones

Owner and Leaders only.

The first line is:

The system won't watch if you don't have any zones created.

Then:

* Zones saved: N
* Rename: Change the name of a current zone.
* Delete: Completely remove any of your zones.
* Add: Create a new Range or Custom Zone
* List: Display a list with the names and numbers of the zones.

On Linden Home only:

Linden Land: send-home off, no parcel ban list, no full parcel zone.

**Add**

Help prints in local chat only. No IM.

Range: Pick a size in meters. It stays on this parcel. Most Linden Homes are fine at 100 m or more. Name it, then submit.

Custom Zone: Two boxes rez. Move Lo to the lowest left. Move Hi to the highest right. Touch either box, tap Save, type a name.

**Range sizes**

* Linden Home: 20, 40, 60, 80, 100, 120, 140, 160, 180, 200 meters
* Mainland / private: Full Parcel, Custom Size up to 4096 m, then 20 through 100

Full Parcel is not on Linden Home. Parcel zones keep the live parcel name. You cannot rename those.

**Custom Zone save**

When Save works you get:

[WD] Secure: sent zone [name] to the Security Panel. The markers will now self-delete.

**Linden Home 400 m to 2000 m**

* New Range and Custom zones cannot be made while the panel sits in that band.
* If a marker sits in that band you get one local warning.
* Save stays blocked until both markers are below 400 m or above 2000 m.
* Watch already ignores that airspace.
* Old zones are not deleted.

## 9. Access

Directors, Leaders, and the owner can open Access.

* Leader [N] = Full control
* Director [N] = Arm, lockdown, access only
* Visitor [N] = May stay, no menu
* Temp Visitor [N] = Stay until midnight SLT
* Restricted [N] = Instant remove. Stays on the list

**List**

Prints names in local chat with profile links.

**Remove**

You get:

Current members of [Role] are below. Use the number next to a name to remove that person.

Then a numbered list. Type the number. Confirm Remove.

If you remove a Leader or Director, that person also gets an IM.

**Add Near**

Picks someone within 20 m.

**Add Key**

Paste a UUID or a username. This path is weaker. Use Add Near or the arrival box when you can.

## 10. Arrival box

When the system is Armed and someone not on a list enters a zone, only the owner gets a box.

* Visitor = stay, keep on the list
* Temp Visitor = stay until midnight SLT
* Restricted = send them away now and keep them on Restricted

The stranger gets a warning IM with the seconds left, unless Lockdown is on.

## 11. Notices

**Enter / leave**

Local chat to Owner, Leaders, and Directors who are on this parcel.

**Region restart**

IM to Owner, Leaders, and Directors:

[WD] Secure - Region Restart Notification: Your region [Region Name] has just been restarted.

**Warn line**

IM only, to the person who is not allowed.

**Arrival**

Owner box, grid-wide.

**Add Zone help**

Local chat only.

## 12. Hover text

When Hover is ON you see version, armed state, parcel, zones, region, last restart, FPS, dilation, and avatar count.

Color:

* Green = current
* Red = update ready
* White = not checked yet

If an update is ready the hover line also says [Update Required!].

Hover Off clears the text. Invisible makes the panel body see-through. Hover can still show.

On Linden Home, hover shows for about 20 seconds after you click the panel.

## 13. Linden Home rules

The product finds Linden Home on its own.

Forced on Linden Home:

* Eject only. No Teleport Home
* No parcel ban list
* No Full Parcel zone
* No Lockdown
* Range cap 200 m
* Scan stays on this parcel
* No new zones between 400 m and 2000 m
* Watch ignores that height band

## 14. Stats

Tap Stats on the panel or on the Owner HUD.

You get version, region, estate, FPS, dilation, avatar count, last restart, zone count, and list counts.

## 15. HUD

**[WD] Secure: Owner HUD**

Get HUD gives this to the owner only. Leaders and Directors do not get a HUD.

Wear it on the same region as the unit. Touch it. Buttons: Menu, Stats, Close.

Update is not on the HUD. Use the panel Update button.

The HUD does not hold the security scripts. There is no Staff HUD.

## 16. Update check

Owner and Leader. Panel button: Update.

You get:

[WD] Secure - Update Check:
Latest: #
Yours: # [Current]

or Yours: # [Needs Update]

If the unit is behind, the owner also gets a shop maps line and a teleport window to Papaya Grove. A Leader is asked to tell the owner.

The unit also checks about every 3 hours. Hover turns red when a newer release exists.

## 17. Transfer

Owner and Leader. Panel button: Transfer.

Send Settings copies lists, zones, and options to another [WD] Secure unit.

Rules:

* Same owner
* Same region
* The other unit must already be a [WD] Secure unit
* Scripts are not copied
* Each unit keeps its own version

Housing is retired. The button name is Transfer.

## 18. Updater

See the [Updater](Updater) page.

Rez it on the ground next to your unit. Do not wear it to update. Lists and zones stay. The Updater deletes itself when it is done.

Same owner. Do not deed the unit. The unit must be Modify.

## 19. Colors and rights

* Red = Disarmed
* Green = Armed
* Yellow = Lockdown
* Orange = Armed, but this object does not have eject rights

Eject works when you own the parcel, or the object is set to the parcel group and that group can eject.

## 20. What this version does not do

* Add by key or username is the weaker add path
* No region-wide scan
* Transfer stays in this region
* No object return
* Lockdown is not on Linden Home

## 21. Daily use

1. Add your zones.
2. Add household people as Visitors.
3. Tap Arm.
4. When a stranger arrives, pick Visitor, Temp Visitor, or Restricted.
5. Use Lockdown only while griefing is happening, then turn it off.
6. Wear the Owner HUD when you are on the region but not next to the unit.
7. Tap Update if hover turns red.