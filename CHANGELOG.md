# Changelog

All notable changes to Strata by JustSimplyDnaie. Versions follow [Semantic Versioning](https://semver.org).
While Strata is in beta (0.x), a MINOR version adds features and a PATCH version only fixes bugs.

## [0.38.4b] — 2026-12-30

For Windows.

- **Discord shows your server.** Your Discord profile says when StrataMC is hosting a server, or relaying one with Beacon. The server's name and address are never shown.
- **Let people find it:** with "Include Beacon's Xbox name" in Settings, Discord, your profile also says which Xbox account to add to join. It's off until you switch it on.

## [0.38.3b] — 2026-12-30

For Windows.

- **Beacon is back sooner after your internet drops out.** It notices a lost connection within about 16 seconds instead of up to 90, waits for the network, and then shows your server again in the same place in the friends list. A short dropout no longer takes it down.
- **Players on more servers count too.** If your server is a hub with others behind it, write their ports under "Also count players on" on Beacon's page. The friends list then shows how many play on all of them.
- **Beacon finds a server that moved** to a new address under the same name, without a new start.

## [0.38.2b] — 2026-12-28

For Windows.

- **Beacon comes back by itself.** If it was on when StrataMC closed, it starts again when StrataMC opens, also after an update, a crash or a shutdown. Stop keeps it off, and a switch on Beacon's page turns this off. After this update, press Start once.
- **Fixed:** "Minecraft Bedrock (your install)" works as a texture pack again, with the blocks and items of all the game's updates.
- **For the command line and AI assistants:** `transfer_player` moves everything a player has into one shulker box for somebody else, as "Transfer player…" does. At first it only shows what would move.

## [0.38.1b] — 2026-12-28

For Windows.

- **Armour trims are shown:** by name in an item's details, on its icon, and on armour that players wear in 3D. The pictures come from your own Minecraft or from Mojang's download. Without them, you see the name.
- **Fixed, signing in the AI player:** Microsoft's page said the request wasn't valid. StrataMC now opens the page without the code in its address and copies the code for you, so you only paste it.
- **Beacon shows the real ping.** It used to show how long the whole check of a server took, which is four or five times as much.
- **Fixed, Beacon:** the waiting room before a server knows the shape of every block, so Minecraft no longer reports missing ones.

## [0.38.0b] — 2026-12-27

For Windows, Linux and Android. Hosting a server works on Windows and Linux.

**Host a server**

- **Show it to friends with one button.** Beacon then shows your server in a friends list, without entering it there again.
- **Restarts that players understand.** Before a restart or a stop, players read why and see a countdown of 15 seconds. "Ready" now only shows when friends can really join.
- **Backups:** by hand, every day while the server runs, and by itself before StrataMC changes the world. The newest 7 are kept, and one click puts a backup back.
- **Texture packs:** pick a file and players get it when they join. You choose if they must use it.
- **Closing StrataMC while your server runs** asks first, tells the players and saves the world. The server also saves when the PC shuts down.
- **The console** of a Bedrock server only takes commands for managing it while cheats are off, such as `say`, `kick`, `op` and the allow list. That goes for AI assistants too. With cheats on, every command works.
- Live commands as buttons, and bringing a player's things over from another world: both for Strata admins.
- The page is shorter, and details are folded away.

**Beacon**

- **Fixed:** Beacon stopped accepting friend requests by itself. If something does go wrong, it says what, and the message goes away as soon as it works again.
- A server that doesn't say how many can play now shows room for 67.

## [0.37.3b] — 2026-12-27

For Windows, Linux and Android. On Linux and Android it also brings everything from 0.37.1b and 0.37.2b, above all this: StrataMC no longer stands still when Beacon shows a public server.

- **Beacon:** the two ways to join, on your home network and in a friends list, are now explained one by one. Settings that only matter at home are hidden when you only use the friends list.

## [0.37.2b] — 2026-12-27

- **Fixed:** StrataMC stood still when Beacon showed a public server, such as a big network with its own address. That was so since 0.37.0.
- **Beacon:** your server keeps its place in the friends list when Beacon or StrataMC restarts. Minecraft's **Reconnect** button should then find it again, instead of looking for the old one.
- **Fixed:** the log hid StrataMC's own version number, because it took it for a web address.

## [0.37.1b] — 2026-12-27

**Beacon**

- **Friends get in on more networks.** If no direct way between a friend and your PC comes about, the game goes by one of Minecraft's own relay servers, as it does between friends in Minecraft. It stays encrypted between your friend and your server. A direct way is still used if there is one: it's faster.
- Beacon shows the ping of each friend who plays through your PC, and the friends list shows how many play. A server that doesn't say how many play is no longer shown with "0 players".
- The Beacon report says whether the relay works.
- **Fixed:** a friend's address could arrive before their request to join. It was thrown away then, and joining failed.
- **Fixed:** on a slow connection, a friend's Minecraft could miss that it was let in, and waited until it gave up. It's told again now.

**Versions**

- The letter behind the version says what it is: `b` is a published one (beta), `a` one that's only being tried out.

## [0.37.0] beta — 2026-12-27

**Beacon: friends can play on a server at your home**

- **No domain, no open port, no certificate.** Run a Bedrock server on your PC or in your home, show it in a friends list, and friends join it like a friend's world, on consoles too. The game goes through StrataMC on your PC, still encrypted between your friend and the server, so keep StrataMC open. It needs a server from Minecraft 1.26.70 on.
- It's also made for connections that share an internet address with others (CGNAT, mobile data). Some networks don't allow a direct connection; then joining fails.
- Consoles on your home network can join such a server through Beacon too.

**Fixed**

- After somebody left, the world could disappear from everybody's friends list until Beacon was started again.
- Friends could wait at "Connecting to multiplayer game" until Minecraft gave up, if Xbox didn't tell Beacon that they had come.

## [0.36.0] beta — 2026-12-27

**Beacon**

- **Servers with a certificate count as online now**, such as Geyser servers with a domain. Beacon asked them only the way they no longer answer, so it called them offline and let nobody join. The AI player can join them too.
- **StrataMC says when consoles may not get in.** A PlayStation only follows to a server with a domain name and a certificate; Minecraft on a PC doesn't mind.
- The server that's showing is now part of your list of servers, instead of a box of its own.
- An address with the port behind it, like `play.example.com:19133`, works now.
- After someone was sent on, Beacon says that Minecraft may ask them to trust the server first.

## [0.35.0] beta — 2026-12-27

**Beacon**

- "Bedrock forwarding" (in the Android app "LAN relay") is called **Beacon** now. It lights up a server on your network, so that consoles and phones can join it. Your saved servers are still there.
- **New: show a server in a friends list.** A Microsoft account shows an open world to its Xbox friends; whoever joins it is sent on to your server, also from outside your home. It can accept friend requests by itself, within seconds. So on a console it's enough to add the account and join. Off at first: it signs in under Minecraft's name, which Microsoft doesn't allow, and the account can be banned for good. StrataMC says so and asks first. Tried with Minecraft for Windows and a big public server. Not tried yet: a small server of your own, and consoles. Not in the Android app.

**Easier to invite**

- **The AI player's account can show as online** to its Xbox friends while StrataMC is open. It's off at first. It takes a second Microsoft sign-in under Minecraft's name, which Microsoft doesn't allow: the account can be banned for good, and StrataMC says so and asks before it does anything. Friends see it as online in Minecraft, never where. Tried with a real account on a PlayStation. Not in the Android app.
- **Joining through an invite works now.** Until now the invite was found, but the world turned the AI player away. It asks Xbox for a place in the world first, as the game does, and gives it back when it leaves. Tried with a world only the invited can join. It needs "Show it as online to its friends".
- In your own world, StrataMC no longer asks whether the owner agrees to an AI player.
- When a server ends the connection without a reason in words, StrataMC says what the number means, where that's known.

**Fixed**

- In the AI player's list of servers, "Forget" could cover "Play here".
- **Add to Claude Code** also works if you only have the Claude desktop app. Before, it said Claude Code wasn't on PATH.
- **Beacon sees the newest Bedrock servers as online.** Mojang's server from 1.26.71 on doesn't answer the old kind of ping, so Beacon took it for offline and let nobody join. It asks both ways now.

## [0.34.3] beta — 2026-12-27

**A player's things as a pack**

- **Save as… > Pack for other worlds** puts everything a player carries into a small pack: inventory, armour, ender chest and XP. Add it to another world, type one command such as `/function alex_things`, and a chest with all of it appears where you stand. Names, enchantments and shulker boxes in shulker boxes stay as they are. The player in the old world keeps everything.
- For Bedrock it's a behavior pack (cheats have to be on in the other world), for Java a data pack. The Java one hasn't been tried in a real game yet.

**Fixed**

- A friend's world was listed twice when two friends played in it.

## [0.34.2] beta — 2026-12-27

**The AI player fights much better**

- **It fights behind its shield.** It walks up with the shield raised, stays at the edge of its reach, and lowers it only to hit. In our duels on a real server, two AI players with the same gear, the new way won 93 of 96 against the old one.
- It takes a shield from its bag into the other hand by itself.
- It eats only when the other player is well away, and stops when they come close.
- How far it reaches, how fast it hits and turns, and whom it may fight stay as they were.

**The right tool, and no other**

- Blocks that no tool helps with (glass, leaves, flowers) are broken with the bare hand. Before, it used whatever it was holding, even its sword, which wears out twice as fast that way.
- It fetches a better weapon from its bag, and hits with a sword rather than an axe if it has one.
- When it's done working it puts the tool away.

**For admins**

- All safeguards can be switched off, or on again, with one button.

**Fixed**

- The start screen showed one file twice when it had been opened in two ways.
- An update is offered only if there is one for your system. Small versions like this one are for Windows only.

## [0.34.1] beta — 2026-12-27

**The AI player**

- **It knows whether it may build and mine.** Without the permission, in adventure mode or as a spectator it says so at once, instead of walking to every block and failing. Where a server puts blocks back (the spawn, somebody's land), it leaves the place alone and goes elsewhere.
- **What kind of world is it?** "About this world" on the AI player's page shows the game mode, difficulty, cheats and game rules, such as whether you keep your things when you die. Your assistant can look them up too, and hears when one changes.
- **On fire, it runs into the nearest water.** Before, it only burned on while it was busy.
- **Armour goes on with a full hotbar too.** It kept changing the pieces over and never put one on.
- **Getting a big heap of wood:** if the last logs can't be reached, it goes on to other trees.
- A death by an ender crystal is no longer blamed on a bed.

**Friends and invites**

- **Accept friend requests by itself.** If you switch it on, StrataMC looks for friend requests to the AI player's account every five minutes while it's open, and accepts them: at most 25 a day, unless you untick that. It's off at first. Invites to Realms and worlds still wait for you.

**Strata admins**

- An account can now be a Strata admin without being an admin of dnaie.com. All that allows is switching safeguards off for testing. While one is off, StrataMC asks dnaie.com once a day whether that still holds, and switches them on again if not.
- What an AI player may do only on a server on your own PC (seeing through walls, hitting very fast, hitting a player first) now has a safeguard for each, and an admin can switch it off right where the option is.

## [0.34.0] beta — 2026-12-27

**Friends and invites, for the AI player's Microsoft account**

- **New square: Friends and invites.** See friend requests and invites to Realms and worlds, accept or decline them, send friend requests, join a Realm by its code or link, and invite friends to a Realm the account owns.
- Nothing is fetched or accepted by itself. Joining a Realm doesn't yet let the AI player play there: you still tick that it's allowed.
- Your assistant can handle these when you ask it to, if you switch that on. It's off at first.
- This is new and hasn't been tried with every account. If Xbox or Realms refuses something, the page says so. Sending world invites isn't possible yet.

**The AI player**

- **It comes back by itself.** When a world in your home network stops answering, it looks for it for 15 minutes and rejoins. A fight you asked for meanwhile starts once you're both back.
- **Gathering understands what you mean:** "cobblestone" is mined from stone, "raw iron" and "diamond" from their ores. If it needs a better tool first, it says so instead of breaking blocks for nothing.
- **"Make a stone axe" is one order now.** With an empty bag it gets logs, makes a table and a wooden pickaxe, digs down to the stone and crafts the axe, without the AI having to think of every step.
- **"Get me 64 logs" is one order too.** It gets them, comes to you and hands them over.
- **Gathering is several times faster.** It takes everything in reach before it picks up, makes itself an axe before a big heap of wood, and looks further by itself when nothing is left in view.
- **It stays out of the water.** It walks round it where there's a way, picks trees on dry ground, and climbs out before it works. If it has no other way, it puts a block under its feet or holds still.
- **It no longer gets stuck for good.** If it doesn't get on with something, it tries the next block or another way, and says so.
- **It tells you how it's going** in the game: what it does first, halfway through a big job, and when it's done.
- With a Microsoft account, its lines in the normal chat now carry the account's number, as Minecraft's own do. Whether others see them also depends on the chat settings of that account.
- A crafting step the server refuses is tried again.
- Its own whispers no longer show up as "the server's answer to your command".
- "What happened" shows the newest events instead of the oldest.

**The start screen**

- Files and copies that are gone are no longer listed, and two files with one name say which folder sets them apart.

## [0.33.1] beta — 2026-12-26

**The AI player's page, sorted out**

- Its settings are now eight squares with icons that show at a glance what's set: Server, Name and owner, AI and fair play, and how it plays: Following, Fighting, Building, Sight, Chat.
- Settings that belong together are now one question. "Guards you", for example, replaces three separate settings about monsters.
- **Settings per server.** How it plays can be the same everywhere, or different on one server.
- **One list for all places:** servers you've used, worlds open at home, Realms and friends' worlds, with one search.
- **Ask it to move.** "Come to my Realm" is enough: the AI goes to another server, world or Realm, but only where you've ticked that an AI player is allowed, or in your home network.
- It now knows what kind of place it's in, so it no longer takes a server's lobby for your own world.
- **"Fight me" works everywhere now:** with a button on the page, and, in your own world or home network, when you ask in the AI's own app. Say "stop" in the game to end it.
- **It notices when chat doesn't get through** in a world that's open to your network, and whispers instead. It also tells you how to whisper to it.
- **It hits faster**, about three times a second, as people do, on every server. "Very fast" still works only on a server on your own PC.
- **"Send game commands you ask for" is on from the start** for new users. If you've used the AI player before, your choice stays.

**Less space, less clutter**

- **StrataMC cleans up after itself.** A copy of a Minecraft world that you didn't change is deleted once you're done with it. Open the world again and you get a fresh copy. Copies with changes stay.
- **New: File > World copies.** See every copy and backup with its size and date, and delete the ones you don't need. Minecraft's own worlds aren't touched.
- **Recent shows each world once,** without colour codes, and says which folder a file is in when two have the same name.
- **The start screen adapts to you:** what you had open last comes first, then the tools you use most, each with its current state. What you use is remembered on your PC only.

**Fix**

- `strata --version` now also shows the version when typed in a Windows console.

## [0.31.0] beta — 2026-12-26

- **New on Android: a companion.** A second player joins the world you have open in Minecraft on the same phone, follows you and guards you. No AI, no account, no PC. Find it under More > Companion.
- **Command it inside Minecraft** with a small round button: Follow me, Come here, Stay, Guard me, Stop, Leave. It also shows its health. Android asks once whether StrataMC may show it over other apps. It works without that too: from its page and from the notification.
- It can also join a world open on another device in your home network, or a server that lets guests in. Realms and servers with sign-in don't work.
- Tried on a real phone (Pixel 8): it was in the world within seconds, followed, stayed, came when called, fought off a monster, and stayed connected while another app was open for a moment.
- **Fix: a black strip beside the camera** on phones held sideways.

## [0.30.1] beta — 2026-12-26

- **Fix: item names showed Minecraft's colour codes** (such as "§r§l§3") in lists, tooltips and Investigate.
- **Phones:** after you pick a world file, the start page says that it's being copied in. Before, nothing happened for a few seconds with big worlds.
- **Phones:** the small buttons in Investigate are big enough for a finger, and progress bars no longer look like buttons.
- Tried on a real phone (Pixel 8): a 1.2 GB world with 325 players opens in about half a minute the first time, and the 3D view runs smoothly.

## [0.30.0] beta — 2026-12-26

- **Preferences sync takes the AI player's settings along:** how it behaves, whose it is, your notes for it and the server it plays on. If you already sync, StrataMC asks you once. It can be switched off in Settings > Account & sync. That you're allowed to play on a server stays a tick on each PC.
- **Its Microsoft sign-in can go along too, if you want.** StrataMC locks it on your PC with a code it makes up, and you type that code on your other PC. dnaie.com only stores the locked version and can't open it. Off until you turn it on. The warning about bans stays the same, and you tick it on each PC.
- **You can take the AI player's settings off dnaie.com again** without deleting the rest of what's synced.
- **For dnaie.com admins:** a safeguard you switch off for testing stays off until you switch it on again, also after a restart. The AI player's page keeps reminding you.

## [0.29.0] beta — 2026-12-26

**Who is that player?** Bedrock worlds never store gamertags as such, but there's more in them than StrataMC used to look at. All of it stays on your PC.

- **Names add-ons have saved.** Land claims, homes, shops and the like often keep a player's name beside their number. StrataMC finds those in any Bedrock world and shows them instead of "Player 683a21f3...".
- **Xbox accounts, for certain.** If a player has written a sign or book anywhere in the world, StrataMC can now tell that it was them, and lists all their signs.
- **Check a guess:** paste an XUID in "Who is ...?" and it says whether that's them.
- Players who are the same account, or played on the same device, are linked to each other.
- **A connected AI can look further.** Every add-on saves things its own way, so an assistant can now search any add-on's data for a player (`addon_data`) and suggest names (`suggest_player_names`). You tick the ones you want. Assistants that were connected before need to reconnect to see these.

**Also:** 0.28 let servers send the AI player on to another one, also for those who had switched that off. The AI player's page now says so once, with a button to turn it off again.

## [0.28.0] beta — 2026-12-26

- **The AI player can send commands you ask for,** also a server's own ones and without operator rights: write "run /spawn" in the chat or whisper it. Off until you tick "Send game commands you ask for" under Servers > AI player > What it may do and see. A second tick also takes them from the AI's own app. It never sends op, kick, ban, stop and the like for somebody in the game.
- **Type a command for it yourself** on the AI player's page while it plays.
- **It knows a server's commands and hears what came of one:** the AI can look up what a server offers and how each command is written, as Minecraft's own suggestions show it.
- **No talking in the game:** "How much it chats" has a new choice, "Not in the game". It then writes nothing into Minecraft and answers in its own app, such as Claude. Commands you ask for, and what you ask it to say, still go out.
- **Changed:** a server may now send the AI player on to another one, such as from a lobby into a game, unless you turn that off under Where it plays. It used to be off. Never to a device in your home network from outside.
- When you change the AI player's settings while it plays, the AI is told what you want now. Before, it only read that when it joined.
- **"Who is ...?" shows what it knows at once,** and the rest fills in while you read. The slow search through the whole world comes last. Signs near a player who has no bed, or whose bed is at the world spawn, are left out: they're everybody's.
- **Fixed:** the field of view setting did nothing in 3D on phones.

## [0.27.0] beta — 2026-12-26

**3D view**
- **Minecraft's own textures are one click away.** A bar above the 3D view offers the ones from your own Minecraft, or downloads them from Mojang. Simple mode shows the Textures menu right in its panel; it used to be hidden under "More options".
- **Field of view:** Settings > 3D view, and beside the view itself, from 30 to 110. After a few minutes in 3D, StrataMC asks once whether you want to see more.
- **Double chests look like double chests**, in Java and Bedrock worlds. Chests also show the top of their lid; with Java packs it was the dark inside.
- **Players hold things as in Minecraft:** swords and tools by the handle, blocks in front of the hand, shields on the arm.
- **Select a sign** to see what it says and some of its NBT.

**Worlds and tabs**
- **Ctrl+W no longer closes your world by accident.** In the 3D view it only flies fast. Elsewhere it asks before it closes a world.
- **Ctrl+Shift+T** opens what you closed last again.
- **New copies replace old ones.** Each time you open a world from Minecraft, StrataMC makes a copy, and the old ones stayed forever. Now older copies of the same world that you never changed are deleted. If you did change one, StrataMC asks first. Recent shows the world's name instead of its folder's.
- Saving a player is one **Save as…** menu now, with StrataMC file or NBT.
- The "Who is ...?" window can be made taller and lower.

**AI player and assistants**
- **After a broken connection it goes on where it was:** it follows, stays with or guards the same player again.
- **StrataMC tells you five days before your sign-in runs out**, in Settings, on the AI player's page and through the AI when it joins. The AI player used to just stop.
- **Changed: the command line needs preferences sync too,** also with `--world`. AI assistants already did. Without it, `strata <tool>` says how to turn it on. That needs StrataMC's window once, so scripts on a computer without a screen can't use the tools any more.

## [0.26.0] beta — 2026-12-26

- **The AI player can join Realms and friends' worlds**, with its own Microsoft account: Servers > AI player > Where it plays > "Find Realms and friends' worlds". That account has to be a member of the Realm, or friends on Xbox with whoever has the world open. The same warning holds: the account can be banned for it. **Very new:** the way there works in our tests, over Minecraft's real service into a test server of ours, but nobody has joined a real Realm or friend's world with it yet. Behind some networks no connection may come about.
- **The AI player can use a server's menus:** lists of buttons, questions, forms to fill in, talks with an NPC and menus made of a chest. It can use a compass or another item that opens one, and it sees the scoreboard, titles and boss bars. It's told to ask you first before anything that costs something, agrees to rules or can't be undone. Assistants that were connected before need to reconnect to see the new tool.
- **"Leave the world" now holds:** the AI can't join again by itself until you press Join now or tick "The AI may join by itself", also after a restart. One button takes all AI players out at once.
- **Fewer settings for the AI player:** in Simple mode one choice stands for several, such as Bodyguard, Companion or On its own, and the nine groups are five. Advanced mode still shows every setting. What you've set stays as it is.
- **It knows you on servers that dress names up:** with colours, ranks in brackets, symbols, hearts or levels around your name, in chat, in the player list and above your head, and also where the server writes the whole chat line itself. Somebody whose rank or message only contains your name isn't taken for you.
- **Fixed, worlds and settings:** closing the window at the sign-in screen threw away unsaved changes without asking. A change an assistant made could be made twice if the connection broke at that moment. A setting changed during a sync was put back, and two open windows overwrote each other's settings.
- **Fixed, sign-in and sync:** cancelling "Sign in again to sync" no longer locks the window. When the sync's sign-in runs out, assistants and the AI player's page now say what to press. A token made while you turned sync off is given back.
- **Fixed, AI player:** "stay with me" understands "no, follow me", and an errand you asked for is finished first. It hits back while a menu is open. A "yes" to killing somebody's animal counts once. Servers can't send it into your home network by a detour. Full servers slow it down much less. With the Microsoft account gone, it can be a guest again.
- **Log:** a few names and addresses that still got through the filter don't any more, and "Off" also counts for StrataMC running without a window.
- An idle window with sync on no longer wakes up every five seconds, and neither does the connection to assistants.

## [0.25.1] beta — 2026-12-26

- **Fix: preferences sync couldn't be turned on again, so AI assistants stayed paused.** "Sign in again to sync" signed you in at dnaie.com, but StrataMC then threw the new sign-in away. This affects everyone who had to sign in again for sync, for example after 30 days. Update, then press **Sign in again to sync** once more in Settings > Account & sync. Your assistant goes on by itself after that.
- The text about the log in Settings says more exactly what it filters out.

## [0.25.0] beta — 2026-12-26

- **If your AI assistant stopped working after this update:** AI assistants now need preferences sync. Press **Turn on preferences sync…** in Settings > AI assistants; you see what's stored in your dnaie.com account before you agree. Your assistant then goes on by itself, without connecting it again. Your worlds stay on this PC.
- The dnaie.com admin check uses the sync's sign-in, so there's no second trip to the browser.
- **The AI player doesn't wander off any more.** After "follow me" or "stay with me" it stays near you, whatever the AI thinks of. It goes further away only when you ask for something, and comes back by itself afterwards. "Stop" or "wait here" ends it.
- Names of players can be written in any case: "dan" finds "Dan".
- **You choose how much StrataMC logs:** Settings > General > Log, from Off (nothing at all) and Crashes only to Normal and Detailed. The log stays on your device and can be deleted there. StrataMC filters chat, names, addresses and keys out of it, but look through it before you share it.
- Adding a Microsoft account: one button opens Microsoft's page with the code filled in, and another copies that link for a private window. Signing in from inside StrataMC has now worked on Windows with a real account; joining a server with it, and all of it on Linux, hasn't been tried yet.
- A server may send the AI player on to another one, such as from a lobby into a game: Servers > AI player > Where it plays. Off until you allow it, and never to a device in your home network from outside.
- After too many joins it says how long to wait. dnaie.com admins can join as often as they need for testing.
- If you tell the AI player to kill an animal that belongs to somebody, such as a trader's llama, it asks you once and does it after your yes. It used to refuse always.

## [0.24.0] beta — 2026-12-26

**Where the AI player can join**
- **Worlds open on a console, phone or PC in your home network**, without a server: Servers > AI player > Where it plays > "Find worlds open in my home network". As a guest it can only whisper there, and you whisper to it. Tested with a PlayStation.
- **Servers that ask for a Microsoft account, at your own risk.** Off unless you set it up under Servers > AI player > Microsoft account. **The account can be banned for it, also for good:** Minecraft's sign-in only accepts the official game, so StrataMC tells it that it is Minecraft, which Mojang and Microsoft haven't approved. Use a separate account that you could do without, never your main one. You sign in on Microsoft's own page; "Sign out and forget" removes it again. **New and not proven yet:** signing in from inside StrataMC hasn't been tried with a real account, and on Linux not at all. Realms don't work yet.

**Whom it belongs to**
- An AI player belongs to one player, and only they give it orders. It can also talk with others, if you like, and tells you what it said to them. From an older version the first name on your list becomes the one it belongs to; the page says so.
- What you say to it reaches the AI first, whatever else it's doing.

**A better bodyguard**
- It also protects you from players who attack you, except in a duel you asked for.
- It goes for archers that keep their distance, behind a shield if it has one, or takes cover.
- When you tell it to fight someone, it hits first and keeps at it until it's done or you say stop. It makes peace when they apologise or run away.

**Seeing and finding**
- It sees the land much further away: near, normal or far, as you choose.
- It can go to, follow and guard a player it can't see at the moment. On servers that aren't on your PC it finds players only like a person could. That safeguard is on for everyone.
- It reads maps.

**More**
- The AI player page is shorter, with less to read.
- It only uses an item once everybody can see it in its hand.
- It can send one simple game command when you ask for it in the game, such as a tp. Off until you allow it, and only where it has operator rights.
- `strata --ai-player-stop` ends an AI player that runs without a window (`strata --ai-player`): it leaves the world politely first. A second start says that one is running already.

## [0.23.0] beta — 2026-12-26

**Play with an AI**
- Servers > AI player: an AI assistant connected to StrataMC can join your Bedrock world as a player of its own. It walks, follows you, chats, gathers, crafts, builds, uses chests, unpacks shulker boxes, eats, sleeps, wears armour and defends itself. To get somewhere it can also dig, bridge and climb, and it says so. Up to four at once.
- Off until you turn it on. It joins only the address you type, listens only to the players you name, and by default sees only what a player would see. A Stop button ends whatever it's doing.
- **It's your bodyguard:** near you it fights the monsters that attack you, and it stays with you while it has nothing else to do. "Stop guarding" in chat ends that until you ask again; the page has it too.
- **You decide how it plays:** whether it follows you, helps when you fight, builds, takes things from chests, gives things away, how much it chats and more. StrataMC holds it to that, whatever the AI wants.
- If the AI falls silent, its player stops and waits near by. It still eats, defends itself and gets out of fire and lava.
- **A local AI can play too:** a model that runs on your own PC can use the AI player over an address only this PC can reach, with a secret token. Off until you turn it on. `strata --ai-player` runs it without a window.
- On a server outside your home network you first confirm that you may use an AI player there. On any server that isn't on your PC it sees and hits no better than a person.
- It joins as a guest, so the server needs `online-mode=false`. On such a server anyone who can reach it can use your name, also to give your AI player orders: keep it in your home network. Signing in with a Microsoft account isn't possible yet.

## [0.22.0] beta — 2026-12-25

**Host a server**
- **Get a server from inside StrataMC.** Pick Bedrock or Java, see the version, the size and where it goes, accept the Minecraft EULA, and StrataMC downloads it from Mojang and picks it for you. It always gets a folder of its own, so servers and worlds you have stay as they are.
- **Your AI assistant can work with the server you host:** see who's playing, read the console, send commands and build. Off until you turn it on in Settings > AI assistants, and only for the server StrataMC runs on this PC. Stopping the server, operators, bans and settings need a second switch. Every command is listed.
- **Bedrock devices can join more easily:** StrataMC sets the ports a new Bedrock server needs (without them, joining from the LAN list failed with the error "Boat"), points out an empty allow list, shows which address to use when the PC has several network adapters, and helps when Windows Firewall blocks the server.
- StrataMC says so when a server needs a newer Java than this PC has, or when Windows blocks the server.
- A server that's slow to read its console can't hold up StrataMC's window any more.

**Worlds**
- Java 26.4 worlds: biomes can be changed again, now block by block as the game saves them. The three new biomes (dappled forest, ice caves and sulfur caves) are in the list.

- Backups made before a change, exported world files and the pack lists the cheats clean-up edits are stored on the disk before StrataMC goes on, so a power cut can't leave them empty.
- Cheats clean-up: a pack that's moved to a backup on another drive is only removed once its copy is complete.

## [0.21.1] beta — 2026-12-25

- Java 26.1 to 26.4: worlds saved by these versions work again. Minecraft changed how it saves them, so StrataMC 0.21.0 and older didn't list the players (26.1 and newer) and read every block as air (26.3 and newer). **Don't edit blocks of a 26.3 or newer world with an older StrataMC.** Biomes of 26.4 worlds can be seen, but not changed yet.
- If a future Minecraft saves blocks in a way StrataMC doesn't know, it now says so instead of reading them as air.
- If the PC freezes or loses power while a world is put into Minecraft, compacted or saved, a whole world is always left: at the next start StrataMC finishes the job or puts the old world back.
- Java 1.21.11 and newer: World settings, the cheats check and AI tools read the new game rules. For 26.1 and newer also difficulty, time, weather and seed, which Minecraft now keeps in other files.
- If the PC or StrataMC stops in the middle of a change, StrataMC offers to put those parts of the world back the next time you open it. A change that fails halfway is put back by itself.
- Bedrock: a save that fails (a full disk, for example) can no longer take later edits with it.
- Android: after a new wallpaper or theme, StrataMC goes back to the world you had open, with the edit you hadn't saved yet. It used to start at the list of worlds.

## [0.21.0] beta — 2026-12-24

**Your changes and your worlds are safer**
- StrataMC asks before unsaved changes are lost: Save, Don't save or Cancel. "Close world" in the File menu used to drop them without a word, and Simple mode only showed a line at the bottom.
- If a save fails, what you were changing stays open, still marked as unsaved.
- **Java worlds that are open in Minecraft** are noticed. StrataMC says so and offers a copy. The other way round, Minecraft doesn't open a world while StrataMC is changing it (on Windows).
- Copying a Java world that's being played could fail on Windows. Fixed.
- Simple mode: opening one of Minecraft's own worlds with "Open a folder" opens a copy, like clicking it on the start page.

**Opening worlds**
- **Zipped Java worlds** open on computers too, also with folders around the world. The same .zip opened again carries on with your copy.
- Picked a folder too high or too low? StrataMC finds the world in it, or asks which one you mean.
- Errors say what's wrong and what to do, with "Try again" where that helps.

**Easier to use**
- **The keyboard is enough.** The map: arrow keys, + and −, Enter for what's in the middle, Space to select. The 3D view: arrow keys to look around. What has the keyboard is easier to see, and questions start on their first button.
- **Help > Keyboard shortcuts** lists them all.
- Errors at the bottom are shown in full, with a warning sign and not only in red. World health says "Error" and "Warning" in words.
- Small windows: the start page's buttons stay readable.
- Windows like World health and Cheats open in the middle, not over the menu and the sidebar.
- **Fix:** "This area" kept showing the chests and mobs of the area you had selected before, with their Delete buttons.
- **Fix:** with that list open, the window slowly grew until it covered the map.

**Android**
- **Fix:** StrataMC could stop with "isn't responding" when Android made its screen anew, for example after a new wallpaper or theme. It now starts again at your worlds.

## [0.20.2] beta — 2026-12-24

- A damaged or made-up structure file with impossible sizes is refused. It could crash StrataMC.
- Host a server: if Java can't be found, StrataMC says so before it starts anything.

## [0.20.1] beta — 2026-12-24

- **Servers is now two buttons:** "Host a server" runs your own server on this PC, and "Bedrock forwarding" lets any Bedrock device join a server somewhere else. Each has its own page, and a green dot while it's running.
- 3D view: flower pots in Bedrock worlds show their plant. They had a pink square instead.
- **Safer updates:**
  - When an update fails its check, StrataMC only says so. It used to offer the release page, where the same file would be.
  - Android: the new version is checked before your browser downloads it.
  - If StrataMC can't change its own folder, the new version goes to your Downloads folder, already checked.
- Windows: other programs (PowerShell, Java) are started by their full path, so a file with the same name next to StrataMC is never used.
- Whether to look for updates is set on each device, and no longer synced.
- A badly damaged Java chunk no longer closes StrataMC when it's saved.

## [0.20.0] beta — 2026-12-24

**Pick your colours**
- Six colour schemes: Amethyst (the new look), Diamond, Grass, Copper (the old one), Redstone and Mint.
- **A light version** of each. StrataMC follows your computer or phone when that's set to light, and is dark otherwise. You can also choose dark or light yourself.
- StrataMC asks for your colours once when it starts. Change them any time in Settings, under Appearance.

## [0.19.1] beta — 2026-12-24

- StrataMC looks for a new version every time it starts, and every few hours while it stays open. It used to look once a day, so a new version could go unnoticed until the next day, and a check without internet used up that day's check.
- Android: saving a picture of the 3D view no longer says the picture "has your changes".

## [0.19.0] beta — 2026-12-23

**3D view: blocks look like themselves**
- Stairs (with their corners), slabs, fences, walls, gates, doors, trapdoors, glass panes, ladders, vines, rails, buttons, torches, lanterns, chains, chests, anvils, carpets, snow layers and many more have their real shape. They used to be drawn as full cubes.
- Logs, furnaces, barrels and other blocks face the way they were placed. Crops show how far they've grown, and tall plants have their upper half.
- Water has a proper surface that slopes where it flows, and shows inside waterlogged blocks. Stained glass, ice and slime are see-through.
- **Look inside** hides everything above a height you choose, to see into houses and caves. The world itself isn't changed.
- **Save a picture** of the view as a PNG.
- Smoother edges, a proper sky, and dark skies in the Nether and the End.
- Blocks you place turn like in the game: stairs and gates away from you, logs along the side you clicked, slabs in the upper or lower half, torches on walls.
- Pointing at a block outlines its real shape, and you can click past a fence or through an open doorway.

**Android**
- **The 3D view is on phones too**: tap the cube on the map. A stick to move, buttons for up and down, drag to look around, pinch to move closer, and tap a chest to open it.

**Fixes**
- Building with an AI assistant in a Bedrock world put wall torches on the wrong side.
- Copying doors from newer Bedrock worlds to Java states turned them a quarter.

## [0.18.1] beta — 2026-12-23

- The dnAI-e card on the start page has a **Set up MCP** button that opens the settings for connecting an AI assistant.

## [0.18.0] beta — 2026-12-23

**A simpler Simple mode**
- Bigger buttons and text, and each thing in one place: Map, Players, World settings, Put into Minecraft, Other worlds, Packs and Servers, all in the sidebar.
- The start page is your worlds: the ones you had open first, then Minecraft's own.
- The map has a few big buttons. The grid, biomes, coordinates, textures and the like are under **More options**.
- A player opens with their inventory, then game mode, health, food and level. The rest is in Advanced mode.
- Double-click a spot on the map for a plain list of its chests, signs and mobs.
- Servers: a big Start button and what to do next, without ports and addresses.
- Advanced mode still has everything. Switch at the top right.

**Android**
- The relay says "Your Bedrock device found it", like the PC app.
- A player's page has fewer technical values, unless Advanced mode is on.

## [0.17.1] beta — 2026-12-23

- The LAN relay works with Minecraft Bedrock. Tested on iPhone, Android, PC and PlayStation.
- The Servers page says "Bedrock device" instead of "console", because it isn't only for consoles.
- Fix: the relay kept showing a red "without a Microsoft account" message after a device had joined fine. That happens when Minecraft hasn't finished signing in yet, which doesn't matter once the device is on the server.
- Fix: "Check my setup" could say StrataMC's own relay was blocking port 19132, if the relay started while the check was running.

## [0.17.0] beta — 2026-12-23

**Simple and Advanced mode**
- StrataMC starts in **Simple** mode: the map and 3D view, players, inventories and world settings, without the raw data (NBT) behind them. Technical fields, database records and file formats are hidden too.
- **Advanced** mode has everything as before. Switch at the top right on a PC, or under More on a phone. StrataMC remembers your choice.
- Data that has no simple view says so, with a button that shows it in Advanced mode.
- In Simple mode, double-clicking a spot on the map lists its chests, signs and mobs.

**Easier to use on a PC**
- The start screen lists your Minecraft worlds. Click one to open a copy; the real one stays as it is.
- **Save**, **Undo** and **Redo** buttons above what you're editing. Before, saving was only in the File menu or Ctrl+S.
- Settings and your account are always in view at the bottom of the sidebar. In a small window they were cut off. Switch account and Sign out are behind your name.
- Updating checks that the new version starts before it replaces the old one. Windows (Smart App Control) can block a version that's only just out; StrataMC then keeps the one you have and says so.
- Fix: "Find in NBT" did nothing while the form was showing. It opens the raw view now.

## [0.16.1] beta — 2026-12-23

- Fix: on a small screen, the window opened partly off the edge the first time. It now fits the screen.

**Security**
- Updates on Windows and Linux are signed now. StrataMC only installs an update signed by JustSimplyDnaie, so someone who got into the download page couldn't send you a changed program. This protects you from this version on. Android already checks this itself.
- A downloaded world can no longer say which of your saves it came from, so "Replace the game save it was copied from" is only offered for copies StrataMC made itself. Unpacking leaves out such notes.
- Preferences sync: after signing in with another dnaie.com account, sync pauses and asks first. Before, this PC's nicknames and settings could be added to the new account, or removed here.
- Damaged or made-up files that unpack to enormous sizes are refused instead of filling the memory or the disk.
- Texture packs can only use files inside the pack.
- Smaller changes: sign-in and sync requests are never redirected elsewhere, downloads have a size limit and always a checksum, a wrong reply can't end your sign-in, and the LAN relay has a limit on connected devices.

## [0.16.0] beta — 2026-12-23

**LAN relay (experimental)**
- Joining from a console works: confirmed on a PlayStation 5 with Minecraft 1.26.70, joining Lifeboat through the Android app. Other consoles and servers haven't been tried yet.
- Fix: Minecraft 1.26.70 consoles left with "Missing structure data from server" while joining.
- Lets in Minecraft 1.26.40 to 1.26.70. Before, only 1.26.70 was let in and sent on; older versions were passed through, which most servers don't accept. Versions newer than 1.26.70 are tried too, and the relay says so.
- When a join fails, the relay says how far the device got (signing in, resource packs, loading, sending on), and what Minecraft couldn't read if it says so.
- Says when a device's Minecraft is too old, or newer than this StrataMC knows.
- **Send a relay report** (phones) and **Copy relay report** (PC): what happened on each join, step by step. It has no addresses, server or player names, or sign-in data.

**World health**
- Fix: "Fix all" said some problems couldn't be fixed when an earlier fix had already removed them.

**Builds between Java and Bedrock**
- **Paste structure** takes a structure from the other edition and converts its blocks: a Java `.nbt` into a Bedrock world, a Bedrock `.mcstructure` into a Java world, and `.schem` into both. Chest contents, sign text and entities aren't converted, and StrataMC says so. Before, it gave an unclear error or pasted nothing.
- Fix: a Bedrock build turned while an AI assistant placed it in a Java world kept its stairs and logs facing the old way.

**Map**
- The Selection window is as tall as it needs to be, so Apply, Paste and Find aren't hidden below its edge.
- Fix: with Replace open, "With" and "Find blocks" were the same box. Find has its own now, and starts with chests.
- Fix: Shift+drag starts at the block you pressed, not a little further on.

## [0.15.0] beta — 2026-12-23

**StrataMC for Android has its own interface**
- Made for a phone instead of shrinking the PC layout: a bar at the bottom for getting around, big rows and switches, and panels that slide up from the bottom. Back always goes one step up.
- **Worlds**: what's open, your worlds, and one button to open another.
- **Map** fills the screen. Dimension, layers, Go to and area selection are buttons on the map. Tap a player to see who it is and open them.
- **Select an area by dragging** (new on phones), then fill, replace, set the biome, find blocks, list mobs and chests, copy and paste, or delete.
- **Players** is a list with where each one was, how many items they carry, and search.
- **Editing a player or the world settings** has tabs (Inventory, Status, Position, Game rules...) instead of one long page. Inventory slots are bigger, and tapping one opens it at the bottom of the screen.
- Choosing an item or block: the suggestions no longer hide behind the keyboard.
- Works in landscape too, with the bar on the side.
- Fix: saving a player, a structure or an NBT file you opened now asks where the file should go. On phones, saving players and structures did nothing before.

**LAN relay**
- New way in for Minecraft 1.26.70: StrataMC lets the device in and sends it on to the server, where it signs in and plays directly. Passing the game through didn't work with servers that encrypt it, which most do. It works in our tests with a Bedrock client; joining from a real console isn't confirmed yet.
- The relay tells you when a device came in without a Microsoft account, and what to do about it.

## [0.14.0] beta — 2026-12-22

**StrataMC for Android (first public version)**
- For phones and tablets with Android 8 or newer and a 64-bit ARM chip. Get `strata-android-arm64.apk` from the release page.
- Open Bedrock .mcworld files, zipped Java worlds and NBT files: 2D map, players and their inventories, level.dat, Investigate, World health and Cheats. Export back to Minecraft, share the file or save it.
- LAN relay: shows a Bedrock server in the LAN games list of devices on your Wi-Fi.
- Sign in with your free dnaie.com account in your browser, then return to the app. It never sees your password.
- "Your worlds" on the start screen carries on with a world you opened before. Opening the same file again uses that copy too.
- World copies stay until you delete them. Only old exports are cleaned up by themselves.
- Tells you when a new version is out.
- Pictures of items in inventories work without a download.
- A Save button at the top appears as soon as you change something.
- Not on Android: the 3D view, hosting a server, AI assistants, Discord and preferences sync.
- The LAN relay is experimental on phones: servers show in the LAN list, but joining from a console through the phone hasn't been confirmed yet.
- Had an earlier test build of StrataMC on your phone? Export your worlds from it, then uninstall it before installing this version. Uninstalling deletes the worlds in the app.

**All versions**
- **Java worlds can be exported** as a .zip with the world in one folder, ready for Minecraft's saves folder. Export only worked for Bedrock worlds before.
- The item field in inventories suggests every vanilla item (tools, food, armour, spawn eggs...), not only blocks.
- Inventories show pictures of chests and shulker boxes instead of their names.
- 3D view: the outline around a highlighted player no longer shows a solid shape beside the item in their hand.

## [0.13.1] beta — 2026-12-21

- **Apply profile from…** backs the player up to a folder next to the world before replacing their items, like Transfer player already did. The window says so.
- Fix: the Transfer player window and the Cheats summary showed an empty box in place of an arrow.

## [0.13.0] beta — 2026-12-21

**Pack editor**
- Make new files, add pictures and sounds from your PC, rename or move files, and delete them. Deleted files and packs can be brought back with Undo, and stay in StrataMC's trash for 30 days.
- **Install to Minecraft:** one click copies a resource or behaviour pack into Minecraft (Java, Bedrock or Bedrock Preview). Click it again after changes to update that copy; the older one is kept in the trash.
- Java packs for Minecraft 1.21.9 up to 26.4: new packs use the new pack format, and you can choose the oldest and newest version a pack works with. Older packs are read and saved the way their version expects.
- Packs converted from Bedrock to Java now work from 1.20.3 up to the newest version.
- .tga textures show a preview.
- Fix: choosing another file or pack threw away unsaved text without asking. StrataMC now asks first, also when you quit.
- Fix: Ctrl+S on the Packs page saves the pack file you're editing.
- Fix: saving a Java pack's details no longer drops the colours from a styled description.
- AI assistants (with changes allowed) can also rename and delete files in StrataMC's own packs.

**Other**
- Linux: your saved sign-in can only be read by your own user account on the computer.
- Global records and Files rows take a click anywhere on the row, and the tabs' close button is easier to hit.

## [0.12.0] beta — 2026-12-18

**LAN relay: joining from consoles (experimental)**
- Added a way for consoles and phones on current Minecraft (1.26.70 and newer) to join relayed servers from the LAN games list: StrataMC connects them to the server itself (a NetherNet bridge). Joining hasn't been confirmed on a real console yet.
- Clearer join messages: you'll see when the server is offline, when the device has a different Minecraft version than the server, or when the connection dropped.
- GeyserMC's public test server is in the saved servers list, handy for checking the relay works.
- "Allow in Windows Firewall" now also opens the ports consoles use to join (UDP 7551 and 19140-19155); you may be asked once more.

**Other**
- The startup animation now shows "by JustSimplyDnaie" under the name.

## [0.11.5] beta — 2026-12-18

- New StrataMC logo: a stack of world layers with a copper top and signal waves above it (editing plus LAN relay and servers). It's the app, taskbar and exe icon, and on Discord.
- A short startup animation (about 2 seconds): the layers stack up, the signal draws out and the name appears. Click or press a key to skip it; Settings > Appearance > Reduce motion turns it off.

## [0.11.4] beta — 2026-12-16

- Packs: a new "This world's packs" tab lists the packs of every open world. Bedrock shows applied, embedded and missing behaviour and resource packs (Marketplace, world template or custom); Java shows datapacks (enabled, disabled or missing) and resources.zip. Open them read-only, copy them to My packs or export them; for worlds not opened read-only you can also apply, unapply, add from My packs or remove, with a backup first. Adding a behaviour pack to a Bedrock world warns that achievements turn off.
- The start screen has a small, closable card for dnAI-e, JustSimplyDnaie's own AI assistant (on Windows it links to dnAI-e for Windows, elsewhere to the web app). StrataMC still works with any MCP assistant.
- LAN relay: current Minecraft (26.x) finds LAN games a new way (NetherNet discovery on UDP 7551) instead of the old pings on 19132, so the relay never showed up. StrataMC now answers both, so the relayed server appears in the LAN list (Worlds or Friends tab). Joining goes through the server's own NetherNet join service; servers that need the player's own sign-in for that (such as Lifeboat) still refuse relayed joins, and StrataMC says so. A full NetherNet bridge for those is being worked on.
- LAN relay, new: a live checklist (relay running, Minecraft found it, you joined), connection check with latency, "Check my setup" (firewall, network type, port, server reachable), a warning with an "Allow in Windows Firewall" button when no LAN searches arrive (now covers UDP 19132, 19133 and 7551), the "Alternative connection fix" per server, favourites and recent servers, and a short setup guide. Server messages show without colour codes or characters the font can't draw.

## [0.11.3] beta — 2026-12-16

- Crash log: if StrataMC ever closes unexpectedly, what happened is written to `crash.log` (and on Windows `stderr.log`) in StrataMC's folder (`%LOCALAPPDATA%\Strata`). It stays on your PC; send it along when you report a crash.

## [0.11.2] beta — 2026-12-16

- Renamed to **StrataMC** (window title, start screen, Discord Rich Presence, messages). Your settings, saved sign-in, packs and backups stay where they are, and the program file is still strata.exe.

## [0.11.1] beta — 2026-12-16

- Fix: an AI assistant's `undo_ai` could lose track of its recent changes when several worlds had been open, or (rarely) match the wrong world after one was closed and another opened. AI change history is now kept per world folder.
- The app's look now comes from a shared theme library that other JustSimplyDnaie apps also use; nothing changes visually.

## [0.11.0] beta — 2026-12-16

**AI assistants can build and analyse**
- Build tools (with "Let AI assistants change the open world" on): `fill` boxes (solid, hollow, walls, outline, frame; replace or keep filters; block mixes like `70%stone_bricks,30%mossy_stone_bricks`), `shape` (sphere, dome, cylinder, cone, pyramid, line), `clone_region` (copy or move, rotate, mirror), `place_blueprint`, `place_structure` (Java .nbt, Bedrock .mcstructure, Sponge .schem) and `build`, which runs up to 200 steps as one Ctrl+Z.
- Blueprints: a compact text format (one character per block, layers of rows). `export_blueprint` copies any build as text, and `place_blueprint` places it anywhere, turned or mirrored, even in a world of the other edition.
- Systems in one call: `place_commands` (impulse or repeating plus chain command blocks, conditional, always active), `place_sign` (front and back text, colour, glow, wax) and `fill_container` (chests, barrels, shulker boxes; "diamond 200" splits into stacks).
- `undo_ai` undoes the assistant's last 1-10 changes, and refuses if the area changed since unless forced.
- Analysis with short answers: `world_overview`, `map_area` (top-down text map or heights), `block_stats` (whole areas or dimensions, sampled when large), `find_blocks` (per-chunk counts and nearest spots), `count_entities`, `read_scoreboard`, `diff_regions` (or a build against its blueprint) and `nbt_keys`.
- Raw NBT: `set_nbt` now edits Bedrock database records and NBT files in the world folder, with several edits per call and a backup first; `read_nbt` reads whole chunks and files.
- Java-style block states work in Bedrock worlds (and the other way round) for common blocks.
- A built-in guide (`help`, the `strata://guide` resource and a "build" prompt) teaches assistants the tools with recipes. Everything also works from the command line (`strata call <tool> '<json>'` and short aliases).

**Packs (new section)**
- Make Bedrock resource and behaviour packs (or a linked pair), Java resource packs and datapacks.
- Open a pack to edit its name, version and description, browse files, preview textures and edit JSON with error checking.
- Import and export .mcpack, .mcaddon and .zip; see the packs in your Minecraft folders without changing them.
- Convert resource packs between Java and Bedrock, with a report of what didn't convert.
- Command builder: Java and Bedrock templates (shops paid in iron, starter kits, effects, titles, scoreboards and more); copy them or save them as functions.
- AI tools for packs: list, read, create, convert, and write files and functions, only inside Strata's own packs folder.

**Servers (new section)**
- LAN forwarding: make a remote Bedrock server show under Friends > LAN Games on Xbox, PlayStation, Switch and phones on your network. Saved server list with start/stop, online status, players and connected devices. Design follows phantom by Justin Head (MIT); credited in THIRD_PARTY_NOTICES.txt.
- Host a Bedrock Dedicated Server or Java server you already have (one at a time): start/stop, live console and commands, server.properties as a form or text, allow list and operators, and copying a world into it (the original is never moved or changed). Strata never downloads servers for you. Running servers stop cleanly when Strata closes.

**Linux**
- Strata runs on Linux: x86_64 and ARM (aarch64) downloads with a menu entry, icon and install script. It finds worlds from the Minecraft launcher, Prism, MultiMC, ATLauncher, Modrinth, Flatpak installs, and Bedrock through mcpelauncher. Settings and data live in `~/.local/share/strata`.
- Updates on Linux download the right Linux version, check it and swap it in.

**Other**
- Discord Rich Presence is now on by default (the world name still only shows if you allow it). Discord is also found when installed as a Flatpak or Snap on Linux.

## [0.10.1] beta — 2026-12-13

- Discord Rich Presence shows "Strata by JustSimplyDnaie" and a "Strata homepage" button (visible to people viewing your profile).

## [0.10.0] beta — 2026-12-13

- Strata has its own icon: in the window, the taskbar, and on strata.exe itself (Explorer, shortcuts, pinned icons). The exe also carries its version and name in Properties > Details.
- Discord Rich Presence (opt-in, Settings > Discord): "Show Strata in Discord" shows that you're using Strata on your Discord profile ("Editing a Minecraft world" with the edition, or "Idle", and how long). Off by default; the world name is only included if you also tick "Include the world name". Only the Discord app on your PC is contacted, and the setting stays on this PC (never synced).
- AI assistants can change the open world (opt-in, Settings > AI assistants > "Let AI assistants change the open world", off by default and only with the read switch on): new tools `set_blocks` (at most 4096 blocks per call), `set_nbt` (player, level.dat or a block entity, by a path like `Inventory[3].Count`, showing old → new), `give_item`, `remove_item` and `apply_health_fix` (fixes from the last `world_health` scan, which now numbers its issues). The setting is checked on every call, read-only worlds refuse, and every change shows in the status bar ("AI assistant: … (Ctrl+Z to undo)") and under "Recent AI changes". Block and block-entity changes are one undo step; player and level.dat changes are backed up next to the world first. Changes go to Strata's copy and only reach Minecraft when you save and export.
- Command line: `strata set-blocks`, `set-nbt`, `give-item`, `remove-item` and `apply-health-fix` (with `--json`). They use the world open in the app; with `--world <folder> --allow-writes` they edit that folder in place instead (never one inside Minecraft's own worlds folder).

## [0.9.0] beta — 2026-12-12

- Book reader: read written books and books & quills as pages instead of raw NBT. Open it by double-clicking a book (or right-click > Read, or "Read book…" in the item editor) in the inventory, ender chest, container, shulker box and bundle editors, or with "Read" next to each book in Investigate. Shows the title, the author ("signed as", since the name is free text), the writer's Xbox account (XUID, with your saved gamertag and the look-up button) and the generation, with "Page 2 of 14", previous / next buttons and the arrow keys. Colours, italic, underline and strikethrough show as in the game (§ codes and JSON text). "Copy all text" and an "All pages" view for reading the whole book in one scroll. Reads Bedrock, Java before 1.20.5 and Java 1.20.5+ books. Read-only for now.

## [0.8.1] beta — 2026-12-12

- Export to Minecraft as a new world: its in-game name now starts with "Strata-" (e.g. "Strata-SimplySurvival 2026").

## [0.8.0] beta — 2026-12-12

- Transfer player… (right-click a player): packs up their inventory, armour, offhand, ender chest and XP (as bottles o' enchanting, total XP ÷ 7 rounded up) with every item's NBT kept, then empties the player. Choose nested shulker boxes ("Inventory", "Ender chest", "XP: N levels (B bottles)" inside one outer box, put in the player's own or another player's first free slot) or a filled double chest at a spot (prefilled from the player's position or the 3D selection; the chest placement can be undone). Optional: full health and hunger, clear effects, reset spawn point. The player's NBT is backed up next to the world first; read-only worlds can't apply.
- Fix: written books stack to 16 (both editions) and cakes stack on Bedrock, so World health and Cheats no longer flag them as bad stacks.
- Chunks are outlined: selected chunks get a copper outline on the 2D map, and Go to a chunk selects and outlines it on the map and as a column in 3D.
- Optimise: no more typing DELETE. Apply asks once (a backup is made by default); only skipping the backup on a big change needs one extra tick.
- Fix: the window no longer freezes while a world's database is compacted (it stays responsive and shows progress).
- Fix: Export to Minecraft no longer copies Strata's own backups (the compaction backup folder, .strata-bak files) into the game save, which could double its size.

## [0.7.4] beta — 2026-12-12

- Fix: item icons for items whose Bedrock and Java names differ (undyed shulker box, cobweb, lily pad, jack o'lantern, music discs and more) now load from a texture pack of the other edition.

## [0.7.3] beta — 2026-12-12

- World health: no more 1,000-per-kind limit. Groups show their full count and Fix all fixes every problem of that kind in one go.
- Go highlights where it goes: the block is outlined in 3D (Esc clears it) and a copper ring marks the spot on the 2D map.
- World health: sulfur, potent sulfur, sulfur spikes and cinnabar are known blocks; old vanilla names (grass, tallgrass, red_flower...) are labelled as older names, and unknown minecraft: blocks as probably newer than Strata, instead of "not vanilla".

## [0.7.2] beta — 2026-12-12

- Recent worlds are now opt-in: Settings > General > Remember recent worlds and files (off by default). With it off, Strata keeps no list of what you opened and never reopens a world on start.

## [0.7.1] beta — 2026-12-12

- Fix: the app froze while the Export to Minecraft window was open (the check for a running Minecraft now runs in the background).

## [0.7.0] beta — 2026-12-12

- Export to Minecraft...: put an edited world back into the game, as a new world or replacing the save it was copied from (worlds opened from On this PC; the old save is moved to Strata's backups first). Refuses while Minecraft is running.

## [0.6.1] beta — 2026-12-12

- Cheats…: behaviour packs show version, author, source (Marketplace Add-On / Marketplace / world template / custom) and whether they run scripts; Marketplace Add-Ons keep achievements on, so they're no longer marked Required.

- Players: right-click a player → "Save player as NBT…" (raw NBT in the edition's own format) or "Save player as Strata file…" (.strataplayer: the NBT plus edition, world, player key, name hint, date and Minecraft version). "Apply profile from…" copies chosen parts (inventory, armour + offhand, ender chest by default; XP, health/hunger, effects, position, spawn, game mode, everything else optional) from a file or another player in the same world; UUIDs and account ids are never copied, other editions are refused, read-only worlds can't apply.
- Inventories, ender chests, containers, shulker boxes and bundles look like Minecraft's container screens: item icons from the texture pack picked for 3D (pixel-crisp, stack counts, enchant glint; names as before when there is no pack or texture), a game-style hover tooltip (name, enchantments, lore, durability, id), and a “Grid + list” view listing every item by name and enchantments beside the grid. Bundles open like shulker boxes in Java 1.20.5+, older Java and Bedrock worlds, and item search (Investigate, AI tools, Cheats) looks inside them.

## [0.6.0] beta — 2026-12-12

- AI assistants: `strata --mcp` is an MCP server (Claude Code, Claude Desktop, Cursor...) and `strata <tool>` a command line with the same read-only tools: find items (by id, name or enchantment), signs, block entities, players, investigate a player, blocks, raw NBT, world health, and "show in app" to jump Strata's map or 3D view to what was found. Settings → AI assistants (off by default) lets them use the world open in Strata; copy-paste setup for Claude Code and other clients.
- World screen → "Cheats…": scans for cheat settings (Bedrock commandsEnabled, the hasBeenLoadedInCreative achievement lock, creative default, experiments, behaviour packs, education features; Java allowCommands, data packs) and cheat activity (creative/operator players, command/structure blocks, barriers and light blocks, command block minecarts, items survival can't have, over-max enchantments and stacks, changed gamerules), each with Required / Optional / Evidence badges and Go buttons. "Just turn cheats off" or "Remove everything cheat-related" preselect fixes you can tick or untick; a summary shows every change, a backup is made next to the world, and block/entity changes can be undone. Optional, clearly marked risky clean-up of a behaviour pack's files and the content it added (blocks, entities, items, tags, scoreboard objectives, dynamic properties, saved structures).

## [0.5.2] beta — included in 0.6.0

- Bedrock worlds whose save is missing database files now open (what's there is shown) with a clear warning, instead of failing with "cannot find the file".

## [0.5.1] beta — included in 0.6.0

- Worlds found on this PC open as a copy by default (safe while Minecraft is running: the game rewrites its database while playing). Live read-only opening is still in the right-click menu.

## [0.5.0] beta — included in 0.6.0

- Sidebar "On this PC": worlds found automatically in Minecraft Java, Bedrock (current + Store + Preview) and launchers (Prism, MultiMC, CurseForge, Modrinth, ATLauncher, GDLauncher). Click opens read-only; right-click → Edit a copy (the game's save is never changed).

## [0.4.1] beta — included in 0.6.0

- 3D: beds render at bed height with the pack's bed texture (Bedrock beds show red; their colour isn't known to the 3D view yet).

## [0.4.0] beta — included in 0.6.0

- 3D: players inside blocks can be selected; the investigated player's bed is outlined; icons above their head show a set spawn (bed) or world spawn (crossed bed).
- 3D: chests, shulker boxes and hoppers use pack textures; click a container to open its contents.
- 3D: armour uses the texture pack's armour textures when it has them.
- Map: zoom out far enough to see the whole world on big worlds; bed / world-spawn icons for the investigated player and their bed marked.
- Bedrock books: author names are treated as chosen by the writer; only the XUID identifies them.
- Save the gamertag you looked up for a XUID (stored on this PC only).
- Optional download of the official Minecraft textures straight from Mojang (you need to own Minecraft).
- The sign-in browser tab tries to close itself after 20 s.

## [0.3.3] beta — included in 0.6.0

- Subtler 3D player highlight (thin outline, faint beam above the head, light ring) so armour and items stay visible.

## [0.3.2] beta — included in 0.6.0

- Players saved on the same spot: clicking the stack lists them so you can pick one.

## [0.3.1] beta — included in 0.6.0

- Preference sync matches the live dnaie.com service (quoted version checks, first-save and busy replies handled, safe delete, device name shown under My Account).
- Version shown in the window title from the first moment.

## [0.3.0] beta — included in 0.6.0

- Settings page (File → Settings…, Ctrl+,): general, appearance (text size, reduce motion), map, 3D, Investigate defaults.
- Optional sync of Strata preferences to your dnaie.com account (off by default; dnaie.com's privacy policy applies; max 10 MB; delete any time).
- World health: Quick scan (~3 s) and Full scan (~9 s), why-it-matters notes, new fixes (duplicate ids, item piles, player values, broken links, items inside shulkers/bundles).
- Optimise: see where space goes (orphan entities, bloated palettes, unused maps, old records…) with Safe/Review/Risky labels, previews, undo or backup, and database compaction.
- 3D: signs drawn with their text as in the game; players wear their armour and hold their items; the investigated player is highlighted.
- Go buttons open the 3D view looking at the spot; Investigate shows signs as sign cards.

## [0.2.0] beta — included in 0.6.0

- Tabs: several worlds and NBT files open at once (Ctrl+Tab, Ctrl+W, Ctrl+T).
- Game-map style 2D map (Minecraft map colours, slope shading, water depth); Detailed style kept.
- Player lists sort by name or profile size (bytes + items held).
- Investigate: explicit places (bed/respawn or world spawn, last position, last death) with Go; signs grouped by place and collapsed; XUID gamertag lookup buttons.
- Every build shows its version and build stamp (date, time, commit) in the sidebar, About box and title bar.

## [0.1.0] beta — first release

### NBT editor
- Opens any NBT file: Java (big endian) and Bedrock (little endian), gzip, zlib or uncompressed, Bedrock level.dat header.
- Form view by default:
  - level.dat: settings, spawn, time slider, game rules as checkboxes, abilities, experiments.
  - Players: status, position, inventory and ender-chest grids, effects, spawn point.
  - Entities, containers, signs and spawners.
- Remaining fields grouped into collapsible categories with search.
- Raw NBT tree: edit, add, rename, delete, reorder, SNBT, search, copy/paste.
- World data menu: level.dat, players (searchable), global records and NBT files of the open world.

### Worlds
- Free dnaie.com account required (sign in once in the browser; remembered for 30 days). Worlds never leave your PC.
- World health check: corrupted or unusual chunks, blocks, entities, players and records, with safe fixes.
- Textured 3D view (Pixel Perfection CE by default, or your own pack from your Minecraft install) and player models showing facing and pose.
- Opening big worlds no longer freezes the window: detailed loading screen with Cancel.
- Update check with one-click, verified updates.
- Java 1.13+ (Anvil, LZ4) and Bedrock 1.2.13+ (LevelDB; `.mcworld` opened as a reusable working copy, exported back).
- 2D map with levels of detail, block and biome colouring, measuring, Go to, spawn marker.
- Player markers, merged into numbered clusters when zoomed out. The map opens at the world spawn.
- 3D view with place, break and pick tools, and entity markers.
- Fill, replace, biome fill, copy/paste, delete chunks, find blocks, entity and block-entity lists.
- Structure export/import (.mcstructure / Java structure .nbt) with rotation and mirroring.
- Undo/redo for world edits; backups before first overwrite.

### Player identification
- Investigate tool ("who is this player?"), run on request and cached per player, findings first:
  - who wrote which sign (Bedrock sign writer XUIDs linked to book authors)
  - every item they hold with Go buttons into the inventory editor (shulker contents too)
  - account IDs and places
  - books and authors, renamed items
  - nearby signs, pets, named mobs
  - neighbours and scoreboard
- Per-world nicknames. Bedrock account-ID records folded into their player.
