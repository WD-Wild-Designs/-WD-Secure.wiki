[WD] Secure watches land you own. It can tell if you are on Linden Home. On Linden Home it turns off tools that would break Linden Home rules. On mainland and private estate, every tool is available. It does not read private estate rules.

The scan stays on your parcel. You can take ban lines down. Flyers can pass over. People who do not belong still get a warning, then they are sent away.

It only watches zones you add. Until you add a zone, it does not watch anyone.

A fresh approach to security in Second Life. Security Panels by Wild Designs.

Panels are made to look like decor, so they can sit in a home or yard and still watch the land.

It comes ready to rez.

## 1. What this product is

On mainland and private estate, every tool is available. It does not read private estate covenants. Check those rules yourself.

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

Do not deed the unit to a group for normal use. Set it to the parcel group only. Deed only when the land is group owned and you turn Land Ban on. Then the panel must be deeded to that group, or the ban list write will fail. Avatar-owned land never needs a deed. Linden Home has no land ban.

**Already inside the panel**

* Engine, Text, Console, Access, Check, Visits, Options, and Airspace
* WD Zone Lo, WD Zone Hi, and WD Zone Frame
* [WD] Secure: Owner HUD

Text draws hover text and indicator color. Engine watches the land.

**Also in the product folder**

* [WD] Secure: Owner HUD
* [WD] Secure - Updater
* This guide as a thin backup. This wiki is the living guide.

Chat label: `[WD] Secure` or `[WD] Secure: Feature`

Owner HUD only.

## 3. First setup

1) Rez [WD] Secure on land you own, or land your group can eject from.
2) If the parcel is group owned, set the object to that group. Do not deed it unless you use Land Ban (see Options).
3) Touch it. The main menu opens.
4) Open Zones and add at least one zone.
5) You do not add yourself. The owner is always in charge.
6) Tap Arm when you are ready.

**Indicator color**

A small light on the panel is the only part that changes color.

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

Zones, Options, Access, Arm, Disarm, Lockdown (not Linden Home), Visits, Update, Transfer, Stats. No HUD.

**Director**

Arm, Disarm, Lockdown (not Linden Home), Access, Stats. No Zones. No Options. No Visits. No Update. No Transfer. No HUD.

**Visitor**

May stay. No menu. Stays until you remove them.

**Temp Visitor**

May stay until midnight SLT. They can leave and come back that same day. Remove them under Access if you want them gone sooner.

**Restricted**

Sent away at once. Stays on the list. On mainland or private estate they can also go on the parcel ban list if Land Ban is On. Restricted never uses the parcel ban list on Linden Home.

Only the owner and Leaders can edit the Leader list. Directors can edit Director, Visitor, Temp Visitor, and Restricted.

**Group tag**

Options can treat people who wear the panel's group as Visitor, Director, or Leader. Default is Visitor. Off means the group tag does nothing. The owner sets this.

## 5. Main menu

Touch the panel, or wear the Owner HUD on the same region.

Help lines are on this wiki, not in the box. Tap **Help** to open the matching page.

**Buttons you may see**

* Access
* Options (Owner / Leader)
* Help
* Visits (Owner / Leader)
* Update (Owner / Leader)
* Stats
* Arm or Disarm
* Zones (Owner / Leader)
* Lockdown (hidden on Linden Home)

Get HUD and Transfer are on Options, not here.

## 6. Arm, Disarm, Lockdown

**Arm**

The system watches your zones. A person who is not allowed gets a warning IM. After the warn time they are sent away.

**Disarm**

Enter and leave notes can still print to staff on the parcel. Removal is off. Visits still log enters.

**Lockdown** (mainland and private estate only)

This locks the parcel so only people already on your lists may stay. Everyone else is sent away and added to Restricted. Not on Linden Home.

There is no arrival box during Lockdown. People are removed at once.

On mainland, Open Airspace stays on during Lockdown. Flyers between 400 m and 2000 m can still pass. The parcel below stays locked to people on your lists.

1) Tap Lockdown.
2) Read the confirm box.
3) Tap Lockdown again.

What happens:

* The indicator turns yellow.
* There is no wait.
* Anyone not on your list is sent away and added to Restricted.
* If Land Ban is On, they also go on the parcel ban list.

Tap Lockdown again to go back to the Arm or Disarm state you had before.

Use Arm for normal days.

## 7. Options

Owner and Leaders only. The page changes to match the land.

**Lines you will see**

* Warn: current seconds
* Remove: Eject, Teleport home, or Linden Homes Rule
* Hovertext: ON or OFF
* Indicator: ON or OFF
* Parcel Ban: ON, OFF, or Linden Homes Rule
* Group Tag: Visitor, Director, Leader, or Off
* Open Airspace for Flyers: ON by default on mainland. Off means the panel scans 400 m to 2000 m too.

**Buttons**

* Warn +5 / Warn -5 (floor is 15 seconds)
* Use Eject / Use TP Home (not on Linden Home)
* Land Ban On / Land Ban Off (not on Linden Home)
* Hover On / Hover Off
* Invisible / Visible (the small indicator only)
* Open Airspace / Close Airspace (mainland)
* Group Tag (owner only). Cycles Visitor, Director, Leader, Off
* Get HUD (owner only)
* Transfer
* Help
* Back

**Land Ban On**

Land Ban On asks Yes or No. Land Ban writes to the parcel ban list. If the parcel is group owned, this panel must be deeded to that group or the ban list write will fail. People are still ejected and added to Restricted. Avatar-owned land never needs a deed. Linden Home has no land ban.

**Open Airspace**

Open Airspace is a mainland feature. Default ON. The panel does not scan 400 m to 2000 m, so flyers can pass. Buttons are **Open Airspace** and **Close Airspace**. Private estates do not need it. On Linden Home this band stays hard locked.

On mainland and Linden Home only, a flyer in that band can get this local message:

"This land is protected by [WD] Secure. You are free to fly through this parcel between 400 m and 2000 m. Open Airspace was made for flyers so ban lines can come down. Brought to you by Wild Designs."

Private estates stay silent.

Visits and Update are on the main menu, not here.

Warn time is how long a stranger has after the warning IM. Lockdown ignores warn time.

Hover Off shows the text while the menu is open, then hides. Hover On stays on. On Linden Home the hover always hides after a short time.

## 8. Zones

Owner and Leaders only.

The menu shows how many zones are saved. Buttons: Back, Add, List, Rename, Delete, Help.

Until you add a zone, the system does not watch anyone.

You can rename any zone, including a parcel zone.

**Add**

Buttons: Back, Range, Custom Zone, Help.

Range: pick a size in meters. It stays on this parcel. Name it, then submit.

Custom Zone: markers and a purple frame rez in front of the panel. Move Lo to the lowest side. Move Hi to the highest opposite side. The purple frame shows the box. It stays locked to the markers on Linden Home the same way it does on mainland. Touch either marker, tap Save, type a name. The frame dies when you Save or Delete.

**Range sizes**

* Linden Home: 20, 40, 60, 80, 100, 120, 140, 160, 180, 200 meters
* Mainland / private: Full Parcel, Custom Size up to 4096 m, then 20, 30, 40, 50, 60, 80, 100

Full Parcel is not on Linden Home.

The zone list in chat starts with Zone List:.

**Custom Zone save**

When Save works you get:

[WD] Secure: sent zone [name] to the Security Panel. The markers will now self-delete.

**Linden Home 400 m to 2000 m**

* New Range and Custom zones cannot be made while the panel sits in that band.
* If a marker sits in that band you get one local warning.
* Save stays blocked until both markers are below 400 m or above 2000 m.
* Watch already ignores that airspace.
* Old zones are not deleted.

**Mainland Open Airspace**

On by default. The panel does not scan 400 m to 2000 m. Flyers can pass. Tap Close Airspace in Options if you want that air scanned. It stays on during Lockdown.

## 9. Access

Directors, Leaders, and the owner can open Access.

* Leader [N] = Full control
* Director [N] = Arm, lockdown, access only
* Visitor [N] = May stay, no menu
* Temp Visitor [N] = Stay until midnight SLT
* Restricted [N] = Instant remove. Stays on the list

Help opens this section.

**List**

Prints names in local chat. Each name is a profile link.

**Remove**

The list prints, then a box asks for the number. Type the number. Confirm Remove.

If you remove a Leader or Director, that person also gets an IM.

**Add Near**

Picks someone within 20 m.

**Add Name**

Type a username or paste a key. Username is not the display name. Resident names use Firstname Lastname.

Use Add Near or the arrival box when the person is nearby.

## 10. Visits

Owner and Leader only. Button is on the main menu.

The panel keeps a short log of who entered a zone. It is for your parcel. It is not a report service.

**What is logged**

* Last 40 enters. The oldest line drops off
* Staff are not logged. Owner, Leader, and Director are skipped
* Visitors, Temp Visitors, and people not on a list are logged
* A line is saved on enter. Walking from one zone to another does not add a second line
* Times are SLT
* The log stays if you disarm. It stays across a region restart

**Buttons**

* List: prints the log in local chat, newest first
* Clear: asks first, then erases the log
* Help: opens this guide
* Back

Each name is one profile link: Display Name (username). Never square brackets around the username.

Stats shows the Visitor Log count.

Transfer copies this log with the other lists.

## 11. Arrival box

When the system is Armed and someone not on a list enters a zone, only the owner gets a box.

* Visitor = stay, keep on the list
* Temp Visitor = stay until midnight SLT
* Restricted = send them away now and keep them on Restricted

During Lockdown there is no arrival box. People who are not on your lists are removed at once.

The stranger gets a warning IM. It names the parcel and the seconds left, unless Lockdown is on.

If they are already Restricted, the IM says they are not permitted on that parcel and will be removed if they enter again.

## 12. Notices

**Enter / leave**

Local chat to Owner, Leaders, and Directors who are on this parcel. These lines do not start with the product name.

Display Name (username) has entered [zone].

Display Name (username) has left [zone].

The whole name is one profile link. Never square brackets around the username.

**Region restart**

IM to Owner, Leaders, and Directors:

[WD] Secure - Region Restart Notification: Your region [Region Name] has just been restarted.

**Warn line**

IM only, to the person who is not allowed.

**Arrival**

Owner box, grid-wide. Not during Lockdown.

## 13. Hover text

When Hover is ON you see version, armed state, protection status, parcel, zones, region, last restart, FPS, dilation, and avatar count.

Protection status next to the Armed / Disarmed line:

* Armed with zones: [Protected]
* Disarmed: [Not Protected, System Not Armed!]
* No zones: [Not Protected, No Zones Exist!]

Color:

* Green = current
* Red = update ready
* White = not checked yet

If an update is ready the hover line also says [Update Required!].

Hover Off clears the text after the menu closes. Invisible / Visible controls the small indicator only. Hover can still show.

On Linden Home, hover shows for about 20 seconds after you click the panel.

## 14. Linden Home rules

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

## 15. Stats

Tap Stats on the panel or on the Owner HUD.

Chat starts with Stats:. You get version, region, estate, FPS, dilation, avatar count, last restart, zone count, list counts, and Visitor Log count.

## 16. HUD

**[WD] Secure: Owner HUD**

Get HUD is on Options. It gives this to the owner only. Leaders and Directors do not get a HUD.

Wear it on the same region as the panel. Touch it. Buttons: Menu, Stats, Close.

Update is not on the HUD. Visits is not on the HUD. Use the panel main menu.

The HUD does not hold the security scripts. Owner HUD only.

## 17. Update check

Owner and Leader. Main menu button: Update.

You get:

[WD] Secure - Update Check:
Latest: #
Yours: # [Current]

or Yours: # [Needs Update]

If the panel is behind, the owner also gets a shop maps line and a teleport window to Mordreds Crossing 200/113/2051. A Leader is asked to tell the owner.

To open the shop link in a new tab: Ctrl + click (Cmd + click on a Mac), or middle-click.

The panel also checks for updates on its own. Hover turns red when a newer release exists.

## 18. Transfer

Owner and Leader. Options button: Transfer.

Send Settings copies lists, zones, options, and the visitor log to another [WD] Secure panel.

Rules:

* Same owner
* Same region
* The other panel must already be a [WD] Secure panel
* Scripts are not copied
* Each panel keeps its own version

## 19. Updater

See the [Updater](Updater) page.

Rez it on the ground next to your panel. Do not wear it to update. Lists, zones, and the visitor log stay. The Updater deletes itself when it is done.

Must be the same owner as the [WD] Secure Panel. Do not deed the Updater.

## 20. Colors and rights

The indicator is a small light on the panel. It is the only part that changes color. If you have made the indicator invisible, you will not see the color.

* Red = Disarmed
* Green = Armed
* Yellow = Lockdown
* Orange = Armed, but this object does not have eject rights

Eject works when you own the parcel, or the object is set to the parcel group and that group can eject.

## 21. What this version does not do

* The visit log is 40 lines
* Scan stays on the parcel the Panel is rezzed on. A one-parcel region is covered. It does not cross parcel lines.
* Transfer stays in this region
* No object return
* Lockdown is not on Linden Home

## 22. Daily use

1) Add your zones.
2) Add household people as Visitors, or set Group Tag if your group should be allowed.
3) Tap Arm.
4) When a stranger arrives, pick Visitor, Temp Visitor, or Restricted.
5) Open Visits when you want to see who came by.
6) Use Lockdown only while you need the parcel locked to people already on your lists, then turn it off.
7) Wear the Owner HUD when you are on the region but not next to the panel.
8) Tap Update if hover turns red.
