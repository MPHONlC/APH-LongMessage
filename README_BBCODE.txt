[CENTER][SIZE="5"][B]APH Long Message (Long Chat Messages)[/B][/SIZE][/CENTER]

[CENTER][I]Type chat messages longer than the game allows. Each send takes the part that fits and keeps the rest in the box for the next one, and it can ask first before you send so many that the game warns you.[/I][/CENTER]

[SIZE="4"][B]Dependencies[/B][/SIZE]
[LIST]
[*] [url="https://www.esoui.com/downloads/info4917-LibAPH.html"][COLOR="#FF69B4"]LibAPH[/COLOR][/url] [COLOR="Gray"][i](Required Unified helpers shared with my addons)[/i][/COLOR]
[/LIST]
Optionals for additional features:
[LIST]
[*] [url="https://www.esoui.com/downloads/info7-LibAddonMenu-2.0.html"][COLOR="#FF69B4"]LibAddonMenu-2.0[/COLOR][/url] [COLOR="Gray"][i](Required for the PC Settings Menu)[/i][/COLOR]
[*] [url="https://www.esoui.com/downloads/info584-LibHarvensAddonSettings.html"][COLOR="#FF69B4"]LibHarvensAddonSettings[/COLOR][/url] [COLOR="Gray"][i](Required for the Console Settings Menu)[/i][/COLOR]
[/LIST]

Without the settings libraries, long messages still work with the settings you have.

[SIZE="4"][B]What it does[/B][/SIZE]
[SIZE="3"][B]Long messages[/B][/SIZE]
Type as much as you like, up to 4,000 characters unless you change it. Once you pass the game's limit, a small note above the box counts the sends. Press Enter and the part that fits goes out, and the rest appears in the box on the same channel for your next Enter. On console, send it as usual and the rest comes back in the box the same way. Every message that leaves is your own press.

[LIST]
[*]Cuts fall on spaces, and never inside an item link, a color code or a letter. A single word or link too long for one send is the one thing that gets cut where it has to.
[*]Every part except the last ends with a mark, [B]--[/B] unless you change it. Leave the mark empty to add nothing.
[*]Slash commands go through whole, however long, up to the limit you set. If the text after a cut starts with a slash, it gets a space in front, so it goes out as chat instead of running as a command.
[*]Letters outside plain English take more than one byte each, so those parts hold fewer letters.
[*]It adds to the game's own chat functions and replaces none of them.
[/LIST]

[SIZE="3"][B]Message guard[/B][/SIZE]
The game shows its Excessive Message Warning when you send a lot of messages quickly, and the server can drop you from the game. It doesn't say how many is too many, so the defaults [COLOR="Gray"][i](15 messages in 2 minutes)[/i][/COLOR] are a safety margin from a test I did.

[b][COLOR="Orange"]⚠️ EXCESSIVE MESSAGE WARNING ⚠️[/COLOR][/b]
In that test the warning came at about 21 sends. Keep the guard on, and lower its count if the game still warns you.

Every chat message counts, long or short, and slash commands don't. At the count, the note above the box shows how long to wait and your next send asks first. [B]Send Anyway[/B] stops the asking until the count drops or the game warns you. If the game does warn you, it asks again before your next send.

[SIZE="4"][B]Slash Commands[/B][/SIZE]
[LIST]
[*]/aphlongmessage: opens the settings [COLOR="Gray"][i](PC, with LibAddonMenu-2.0)[/i][/COLOR].
[*]/aphlongmsg: turns long messages on or off [COLOR="Gray"][i](PC)[/i][/COLOR].
[/LIST]

[center]
[b][COLOR="Orange"]⚠️ CONSOLE TESTING NOTES ⚠️[/COLOR][/b]
This addon was developed and tested on [b][COLOR="#FF69B4"]PC / Steam Deck[/COLOR][/b] [COLOR="Gray"][i](using Force Console Flow for console testing)[/i][/COLOR].

[SIZE="4"][B]License[/B][/SIZE]
Copyright © 2026 @APHONlC. All rights reserved. See LICENSE.md.

This add-on is not created by, affiliated with, or sponsored by ZeniMax Media Inc. or its affiliates. The Elder Scrolls® and related logos are registered trademarks or trademarks of ZeniMax Media Inc. in the United States and/or other countries. All rights reserved.

For permissions or inquiries, contact @APHONlC on ESOUI.

[SIZE="5"][COLOR="Red"]Credits[/COLOR][/SIZE]
[b][COLOR="Orange"]I would like to thank the following:[/COLOR][/b]
[COLOR="Gray"][i](For providing resources and their awesome projects)[/i][/COLOR]
[url="https://wiki.esoui.com/Main_Page"][color=#fa9c1b]ESOUI Wiki[/color][/url]
[url="https://github.com/esoui/esoui"][color=#fa9c1b]@sirinsidiator[/color][/url]
[url="https://www.esoui.com/downloads/info4074-ESOluaAPIintellisenseforVisualStudioCode.html"][color=#fa9c1b]@Flat-Badger-1971[/color][/url]
[url="https://www.esoui.com/downloads/info2601.html"][color=#fa9c1b]@Baertram[/color][/url][COLOR="Gray"][i](Mer Torchbug - Fixed and Improved "Variable inspector/Scripts/Events/and more")[/i][/COLOR]
[url="https://www.esoui.com/downloads/info7.html"][color=#fa9c1b]@sirinsidiator & @Seerah[/color][/url][COLOR="Gray"][i](LibAddonMenu-2.0)[/i][/COLOR]
[url="https://www.esoui.com/downloads/info584.html"][color=#fa9c1b]@Harven & @votan[/color][/url][COLOR="Gray"][i](LibHarvensAddonSettings)[/i][/COLOR]

[b][COLOR="Orange"]Requested By:[/COLOR][/b]
[color="#FF69B4"]@AHB182[/color]
[color="#FF69B4"]@HeyIt'sAmber[/color]

[b][COLOR="Orange"]Testers & Suggestions:[/COLOR][/b]
[color="#FF69B4"]@Drakius192[/color]
[color="#FF69B4"]@AHB182[/color]
[color="#FF69B4"]@HeyIt'sAmber[/color]

[b][color=#9CD04C]Check out my other addons/projects:[/color][/b]

[url="https://www.esoui.com/downloads/fileinfo.php?id=4388#info"][color=#fa9c1b]Auto Lua Memory Cleaner[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4116#info"][color=#fa9c1b]Permanent Memento[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=3249#info"][color=#fa9c1b]Tamriel Trade Center, HarvestMap, ESO-Hub, ESOUI Auto-Updater[/color][/url] [COLOR="Gray"][i](Linux, macOS, SteamDeck, & Windows)[/i][/COLOR]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4965#info"][color=#fa9c1b]APH Search[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4964#info"][color=#fa9c1b]APH-On Manager[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4963#info"][color=#fa9c1b]APH Profiler[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4962#info"][color=#fa9c1b]APH FPS Graph[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4961#info"][color=#fa9c1b]APH CodeRunner[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4922#info"][color=#fa9c1b]Character Bound Item Hider[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4923#info"][color=#fa9c1b]One APH a Time[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4960#info"][color=#fa9c1b]ALC Benchmark[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4917#info"][color=#fa9c1b]LibAPH[/color][/url]

[b][color=#ff3300][SIZE="4"]BUG REPORTS[/SIZE][/color][/b]
If you encounter any issues, please submit a report [url="https://www.esoui.com/portal.php?id=360&a=listbugs"]here[/url]
For feature requests, please submit them [url="https://www.esoui.com/portal.php?id=360&a=listfeatures"]here[/url]
[/center]