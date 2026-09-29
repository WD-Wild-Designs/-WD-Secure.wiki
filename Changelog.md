Current release: **0.9.1** (2026-09-29)

Version checks read:

https://raw.githubusercontent.com/WD-Wild-Designs/wd-secure-version/main/wd-secure-version.txt

Shop link in that file is Papaya Grove. Owners get a short clickable shop name plus a Load URL box. The raw slurl is not printed in local chat.

## 0.9.1

Version check now reads the Wild Designs org file. Panel and Updater hover add "by Wild Designs".

Prior 0.9.0 notes stay below.

### Features in this build

* Label [WD] Secure or [WD] Secure: Feature.
* Parcel-only scan. Watch is zones only.
* Roles: Owner, Leader, Director, Visitor, Temp Visitor, Restricted.
* Access lists with List, Add Near, Add Key, Remove by number.
* Arrival box to the owner, grid-wide.
* Enter and leave Direct on parcel with cached Display Name [username].
* Warn IM to trespassers. Restart IM to staff.
* Options page changes for Linden Home vs mainland / private estate.
* Custom Zone Lo / Hi markers with Save and Delete Pair.
* Range sizes, Full Parcel (not on Linden Home), Custom Size.
* Zone List, Rename, Delete from Direct chat numbers.
* Lockdown with confirm, yellow hover, restore previous Arm state. Hidden on Linden Home.
* Owner HUD and Menu HUD. Get HUD. Auto-offer when added as Leader or Director.
* HUD buttons: Menu, Stats, Close.
* Panel buttons: Update and Transfer (Owner / Leader).
* GitHub version check. Owner docs live on this wiki.
* Auto version check about every 3 hours. Hover green or red.
* Transfer Send Settings on the same region, same owner.
* Updater rezzed on the ground. Loads Engine, Console, Access, Check. Gives Lo, Hi, both HUDs. Deletes itself.
* Stats: region, estate, avatars, FPS, dilation, last restart, list counts.

### Fixes in this build

* HUD no longer turns into a security unit when payload scripts run inside it.
* Updater no longer remote-loads from an attachment. Rez on the ground.
* Illegal load on a no-mod unit. Sold linkset stays Modify.
* Stack-Heap Collision in Console. HTTP and Transfer live in Check, not Console.
* Double main menu on one touch. Touch debounce added.
* Offline leave said unknown. Names are cached.
* Maps slurl with a space was cut in local chat. Shop link is now a short clickable name plus Load URL.
* Version check slurl dropped on a second chat line. It is now in the same Update Check block.
* Quick Start used to fire when the Updater loaded scripts. It now fires on a real rez only.
* Keepers and Stewards words removed from menus. Stored keys are unchanged.
* Parcel ban list and Lockdown cannot turn on for Linden Home.
* Full Parcel zone blocked on Linden Home.
* Marker hover tells you lowest left and highest right in plain words.
* Housing is retired. The button is Transfer.

### Known limits (not bugs)

* Add by key / username is the weaker add path. Use Add Near or the arrival box.
* Transfer cannot leave the region.
* No region-wide scan. Parcel only.
* No object return.
* Lockdown is not available on Linden Home.