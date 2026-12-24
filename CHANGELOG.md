# Changelog / Popis promjena

**English** · [Hrvatski](#hrvatski)

All notable user-facing changes to MeshOne Go, newest first.

## 2.6.6

- **Sensors can be managed like repeaters:** the contact screen of a sensor now has "Open management", with telemetry, a command line and settings (name, radio, position, clock, advert intervals, admin password, restart and more). Only what sensor firmware supports is offered.
- **Login to a sensor without a password** works when the sensor already knows your node, for example as admin.
- Quick buttons of the command line are separate for sensors, with commands for attached sensors and digital outputs.
- **GPS switch for remote nodes:** turn the GPS of a repeater, room server or sensor you manage on and off in its Settings, without typing commands. For a companion that allows you remote commands the switch is above its command line.

## 2.6.5

- **Try it without a device:** the connection screen has a demo node with made-up contacts, messages and repeaters. It works without a radio and without internet, and nothing is sent. Any password works for signing in to its repeaters.

## 2.6.4

- Prepared for Android 16 and for phones with 16 KB memory pages.
- A link to the privacy policy in Settings, About.

## 2.6.3

- **TX duty cycle after a restart:** the value for the last hour could be far too high, with a false notification about the legal limit, when the repeater had restarted within the last 7 days. The app compared the reading with one from before the restart. The value now matches the chart.
- The scale of the TX chart no longer goes below zero.
- **Telemetry:** the battery percentage stands next to the voltage of the node, and a "Copy coordinates" button copies its GPS position.
- **Time of the GPS position in telemetry:** a repeater, room server or sensor with firmware 1.19 or newer, where you are logged in as admin, now also shows when its GPS had that position ("GPS read 12 min ago"). It costs one more short request. The map shows it for the node you follow too. A companion of your own is asked directly while it is connected to the app, otherwise over radio, when it allows remote commands (CLI) for the node you ask from.
- **Remote commands to a companion** were sent in a form it does not run; fixed.
- **Map, when the GPS of your node is off or has no fix:** its dot is grey and shows how old the position is ("GPS off · 3 h ago"). The last position and its time are kept on the phone.
- **Pasting a text that is too long** no longer does nothing: the whole text appears with a red counter, and sending waits until it is shortened. The same goes for the owner info of a repeater.

## 2.6.2

- **TX duty cycle of the last hour** for the repeaters in My repeaters and rooms: the device screen, the list and the widget show how much of the last hour the repeater transmitted, instead of the average since power-on. It turns orange and red as it nears the legal limit (10 % at 869.4–869.65 MHz, 1 % elsewhere in 868 MHz), and a notification comes when it goes over it.
- **TX chart:** a separate chart of the TX duty cycle under the battery chart, with the legal limit as a dashed line. A line put on one chart stands on the other too.

## 2.6.1

- Minor refinements to the Glass theme.

## 2.6.0

- **Two new themes** in Settings, Appearance: **Aurora** (see-through panes over soft coloured lights) and **Glass** (clear glass cards with a bright rim over dark teal with soft coloured lights, with a blue accent). In both, the bar at the bottom floats and list rows are cards.
- **Messages stay with their channel:** when another channel got the same place on the node, it showed the messages of the previous one. Messages, the scope and the notification setting now follow the channel, also when channels are changed from another app.
- **Adding a channel never overwrites another one:** when the node did not answer for one of its channel places, the app took that place as free. It now checks with the node first.

## 2.5.19

- **Lines on the charts:** tap the battery chart or drag along it to put a line on a reading and see its time, voltage and percentage. A second line marks a period: its length, the change, and the lowest and highest reading. Both lines can be dragged, and the period can be zoomed in. The noise and SNR charts have it too. The battery now takes the whole width in Readings.

## 2.5.18

- **Order of the nodes:** with several nodes connected, hold a node in the node list and drag it to change the order. The node chips in the header follow the same order, and it is kept for the next connection.

## 2.5.17

- **How far away an advert came from:** Received adverts now show how many hops away the sender is ("direct" when it is in range), the distance and direction from your node when both have a location, and the signal (SNR, RSSI) at your node. Details show the route through named repeaters and how many different routes the advert came by.
- **Hop animation:** the advert details show a dot travelling from the sender through each repeater to you, with the hop counter going up.
- **Advert on the map:** a "Map" button shows the sender's position and every route the advert came by, with the same playback as message routes.
- **"Direct range" filter** in Received adverts.
- Hops are recorded only for adverts received from this version on, while the app is connected.

## 2.5.16

- Minor improvements.

## 2.5.15

- **Trace to a repeater with no known path:** Trace used to go only to direct neighbours when the contact had no stored path (shown as "Flood"), so a repeater reached through other repeaters never answered. Trace now discovers the path first (or uses the one just discovered) and measures along it.
- **Discover path saves the path:** with the automatic route, the discovered path is now stored on the node, so messages, logins and Trace use it. The firmware only reports a discovered path and does not store it.

## 2.5.14

- **TX duty cycle of the connected node:** the header now shows "TX x %" next to the battery: the share of time the node transmitted over the last hour (as much of it as the app has seen; at first the average since power-on). It turns orange from half of the EU limit for the node's frequency (10 % in 869.40–869.65 MHz, 1 % elsewhere in 863–870 MHz) and red from 80 % of it. Read every minute over the link to the node, not over the radio.
- **"TX duty cycle" in Readings:** a card with the value, a bar against the limit and the figures for 10 minutes, the last hour and since power-on.
- **Repeaters:** the repeater status and admin screens show TX / RX since power-on as a percentage too; "My repeaters and rooms" shows the recent TX duty cycle, worked out from the last two checks, instead of the average since power-on.
- **Delete messages:** Settings → Contacts and messages has a new "Deleting messages" section: delete all DMs, all channel messages or all messages kept in the app for the chosen node, each after a confirmation that says how many will go. Nothing changes on the node.
- **Header of a VPN node:** a long address no longer leaves a gap before the battery; it is cut with "…".

## 2.5.13

- **GPS of the node:** when the connected node has a GPS, "Node location" has a switch to turn it on or off and shows its state in plain words (e.g. "power saving · sleeps in 6 min · no fix · 0 satellites · last sync 20:46", in local time).
- **GPS position and published position, clearly apart:** the GPS position (where the node really is, from its telemetry) and the published position (what the node sends in adverts and others see) can differ, because the firmware does not always copy one to the other. The location dialog now shows them in two blocks: the GPS position is read when the dialog opens, with "Show on map" and "Publish this position" (copies it into the published one), and a note when the two differ (e.g. "Differs from the GPS position by 9.8 km"). The "Location" row in Node settings shows both when they differ.
- **One dot for my node on the map:** my node's dot and the bottom-right button now use the GPS position when there is one; a published position elsewhere gets a small grey mark joined by a dashed line ("Published position, this is what others see").
- **GPS nodes on the map:** a "GPS nodes" button lists your node (with its GPS state) and contacts whose telemetry carried a position; picking one refreshes its position and follows it, with "Refresh location" and automatic refresh. While following your node the panel shows the GPS state and when the position was read.

## 2.5.12

- **Animation on the trace map:** "Trace over the map" now has the same animation controls as the message route view: play, pause, step hop by hop, stop and record a video. The dot travels leg by leg, the map follows it, and the SNR labels appear as each leg is done.
- **Searchable repeater list for manual routes:** when you add a repeater to a manual route (for a DM or towards a repeater), the list opens with a search field; search by name (with or without diacritics) or by hex. The list stays open after a pick, so several repeaters can be added one after another, and shows the route built so far.
- **Repeaters with the same hash:** a route holds only the first byte of each repeater's key, so two repeaters can share it (e.g. `fb`). The app now remembers which one you picked and shows its name, marks shared hashes in red in the list and in the route, and explains that any of those repeaters can forward the message.
- **Route type shown next to the path:** the chat header and the contact screen now always show whether the route is automatic, always flood or a manual path.

## 2.5.11

- **Node console sends every command to the node:** each line typed in the node console now goes as typed to the connected node's own CLI (MeshCore 1.18+ over Bluetooth or USB), so custom firmware commands such as `get radio.rxps` work, and the node's own answer is shown. On older firmware the console still translates the usual commands itself, and `get <variable>` / `vars` read the custom variables fresh from the node.

## 2.5.10

- **Battery percentage like the original app:** the battery percent is now linear from 3.0 V (0 %) to 4.2 V (100 %), the same as the original MeshCore app; before it started at 3.3 V and showed far too little. Battery alarms in percent now trigger at a lower voltage, so check your limits.

## 2.5.9

- **Clearer error when sharing a contact:** when the node cannot share a contact over the mesh, the app now says that the node has no saved advert of that contact and suggests sharing the card or QR, instead of the wrong "list is full" message.

## 2.5.8

- **Device counts:** Settings → Device and maintenance → About the device now shows how many contacts and channels are used on the device, for example 187 / 350 and 3 / 40.

## 2.5.7

- **Detected channel shows its message:** when a #channel is detected, the message that revealed it is saved to that channel as soon as you add it, so you can see why it was detected.

## 2.5.6

- **Noise in the widget:** the wide *My repeaters and rooms* widget and the list in the app now show the noise floor next to SNR and TX. The battery moved under the name, next to the time of the reading.

## 2.5.5

- **Record the route animation:** the camera button on the route map plays the animation from the start, records it as a sharp, smooth video (with the hop and repeater label, and under the map every route on the map written out, each marked as its own dot goes on, also the repeaters with no position, the place reached marked) and opens sharing when it ends.
- **Reply in DM picks the contact:** when the author of a channel message is not among your contacts by that exact name, a list of your contacts opens, the most alike names first, with a search field.
- **SNR and noise charts:** a device in *My repeaters and rooms* now shows SNR and noise over the last 24 hours or 7 days, next to the battery.
- **Quiet hours for monitoring:** in the monitoring settings, choose the hours when its notifications stay silent; what happened meanwhile comes as one notification when they end.
- **Node busy:** when the node answers that it cannot send right now (its queue is full), the app waits a few seconds and tries once more, and if it is still busy says so in plain words.
- Names of repeaters outside the visible part of the map are no longer drawn at its edge (they showed up before the dot reached them), and names no longer jump from side to side while the map moves.
- **Route animation controls:** while the dot travels, the route list under the map marks the place reached on every route at once; pause and resume, step one hop forward or back (also before starting: the map zooms to the start and waits for the next step), and a label in the corner shows the hop count and the name of the repeater the dot has reached.
- **On mains power without a battery:** a new switch on each repeater or room server. When it is on, the battery is not shown anywhere and there is no battery alarm; the list and the widget show a plug symbol in its place.
- **Order of My repeaters and rooms:** a new button in the list opens editing of the order: drag a device by its handle or move it with the arrows. The widget and the checks follow the new order at once.
- **Checks by hand go through the Nadzorni node:** the refresh in *My repeaters and rooms* and on a device now works like the widget: only through the Nadzorni node when one is chosen, with a short message when it is not connected or does not have the contact.

## 2.5.4

- **Animated message route:** the map first zooms to the start and only then does the dot set off, the animation is 20% faster, and where repeaters are close together the map zooms in closer.
- **Reply in DM:** a long press on a message in a channel now also offers *Reply in DM*, which opens the private chat with the author with the message quoted.

## 2.5.3

- **Animated message route:** the route map of a message has a play button. A tap draws the route hop by hop the way the message travelled, with a dot moving from the sender to the receiver while the map follows it and zooms in where the repeaters are close together and out on long hops; with several routes they all run at once. Tap again to stop. Without it the map looks as before.

## 2.5.2

- **Widget refresh always goes through the Nadzorni node:** the refresh icon in the widget now sends the check only through the Nadzorni node. If it is not connected, or does not have the device as a contact, a short message says so instead of using another node. Without a chosen Nadzorni node it works as before.
- **Node switcher in the header:** the short tags of all nodes always stand together on the left and a tap on one switches to it. The chosen node is ringed, and its name, link and battery are written to the right of the tags.

## 2.5.1

- **My repeaters and rooms laid out like the widget:** one line per device with the name and the time of the last reading under it, a refresh icon, SNR, TX airtime and the battery, all in aligned columns. A device that does not answer shows the time since its last answer in the battery column.

## 2.5.0

- **Repeater and room management redone, like in the original app:** on a repeater or room contact, *Open management* opens a screen with three tabs: *Status* (request it with the refresh icon), *Command line* (with the editable buttons) and *Settings*.
- **Settings:** name and public key, the radio (frequency, bandwidth, SF, CR) and a list of tools: owner info, advert, advert intervals, position, clock sync, admin and guest password, identity key, regions, neighbours, network settings (flood hops, loop detection), repeat mode, telemetry, reboot and version. Everything asks the device only when you tap a refresh icon, so mesh traffic stays small. A guest login shows only what a guest may see.
- **Login and questions to a repeater work like a direct message:** first the stored route, as many times as set under *Direct message retries*, then flood, the same number of times; only one question per device is on the air at a time. A refused login stops at once. The login bar shows which attempt is running, and a failure says why (no reply from the repeater, the node cannot send, or the repeater refused the command).
- **Management no longer blocks on login:** the screen opens straight away and a bar at the top offers *Log in* or *Guest* only when you are not logged in.
- *Repeat settings* is now called *Repeater function*.
- The ACK answer now carries the route: for a direct message it is the reverse of your route to the contact, and for a message that came by flood it shows at least the hop count the node counted, instead of 0 hops.
- A repeater's neighbours are listed like your own neighbouring repeaters (signal quality, SNR, distance, time).
- Region management shows the regions as a tree: add a region inside a chosen parent, switch flood on or off with one tap, remove with a confirmation. Changes are saved on the repeater at once.

## 2.4.3

- **Widget *My repeaters and rooms*:** under each name a small time shows when that device was last read (with the date when it was not today). The lines are a little tighter so everything fits.

## 2.4.2

- **Firmware in the node settings:** Settings › Node shows the firmware on the node (version, build date, protocol) and the hardware model; a tap copies it.

## 2.4.1

- **Charts with times and values:** the battery and noise charts now show the time of the start, the middle and the end under the chart (with the date when the chart spans more than a day) and the value of the top and bottom dashed line.

## 2.4.0

- **My repeaters and rooms** (menu › *My repeaters and rooms*, or *Add to mine* on a repeater or room server contact): a list of your own repeaters and room servers with their state, battery and signal, checked automatically.
- **Monitoring node:** you choose one saved node at a fixed place (for example the one reached over Tailscale). Only it sends the automatic checks; while it is not connected the checks wait, and after two hours you get one notice.
- **Even checks:** the interval is one round through all devices and is spread over them, so 60 min with 5 devices means one request every 12 minutes, and there is only ever one request on the air. Adding or removing a device recomputes the schedule.
- **Device page:** battery, RSSI/SNR, noise, uptime, airtime, packets and errors, a battery chart for 24 h / 7 days, the route from the monitoring node and admin commands (neighbours, advert, clock sync, version, reboot, CLI). Manual refresh and commands can go through any connected node that has the contact.
- **Routes:** per device *Auto*, *Flood* or *Manual* (pick repeaters by hand, with the neighbours of the last hop offered). When a manual route does not answer twice in a row you are told, the next check goes by flood and the path found is saved as the new route.
- **Alarms per device:** battery below a limit, no answer to N checks in a row, and a detected restart. Notifications have their own channel in Settings › Notifications.
- **New widget *My repeaters and rooms*:** you tick the devices it shows; it shows as many as fit its size (a wide widget adds the SNR and TX airtime) and you can place more widgets for other devices. A small refresh icon on each line checks that device right away. The values stand in aligned columns.
- **The monitoring node is also recognised by its key or name**, so it counts as connected also when it is connected through another saved entry (USB, Bluetooth, other address). When it connects again the checks go on by themselves, planned from the time of the last check.
- **Passwords:** in every password field (login, monitored devices, Tailscale key) the character you just typed shows for a moment, and the eye on the right shows or hides the whole password.

## 2.3.4

- **Tailscale with the screen off:** the "Connection to the node lost" notice no longer pops up every few minutes. The link check over Tailscale now gives the tunnel three chances 10 s apart to wake up, and if the link drops anyway, you are told only when the node is still unreachable after two minutes (the app reconnects by itself in the meantime).

## 2.3.3

- **Widget *Messages, overview*:** it now lists the unread messages themselves (up to three conversations, newest first, with the number of unread in each), and tapping one opens that conversation. The batteries are shown with the battery symbol, as in the compact nodes widget. With nothing unread it only says so.
- **Notifications:** a message notification now has a *Reply* button with a text field, so you can answer a channel or a contact right from the notification, without opening the app. The reply goes out through the node the message came from. The *Mute* button is gone from notifications.
- **Muted contact:** in a chat with a muted contact the crossed-out bell now shows at the top right, before the other icons (the same symbol as in the contact list).

## 2.3.2

- **Widget *Messages, overview*:** when something is unread, a tap opens that unread conversation straight away.
- **Channel widget:** choosing another channel with *Edit* now really changes what the widget shows (the old channel stayed).

## 2.3.1

- **Widget *Nodes, compact*:** a battery symbol that follows the charge sits next to the percentage. Tapping the node name opens the app on that node, tapping the battery opens its readings (telemetry), and tapping the message counter opens the newest unread conversation of that node.
- **Widget *Nodes, cards*:** tapping a card opens the app on that node.
- **Channel widget:** the title reads "Channel: #name" with a gap under it, and the quick replies look like the filter buttons in the app. Tapping a quick reply first asks "Send this reply?" in a small window and sends only after you confirm. Changes to the quick replies in Settings are saved automatically and show in the widget at once.
- All widgets can be resized down to a very small size. Settings › Widgets › **Widget appearance:** the transparency of the background of all widgets.

## 2.3.0

- **More widgets:** next to the existing widget there are now *Nodes, compact* (one line per node), *Nodes, cards* (coloured battery bar and the link), *Messages, overview* (unread and the latest message) and *Channel with reply*.
- **Channel widget:** when you add it you pick a node and a channel; it shows the latest messages of that channel. You answer right from the widget: *Reply* opens a small text window and the quick buttons send a ready-made text with one tap. The message always goes out through the node of that channel.
- Settings › **Widgets:** edit the three quick replies and add widgets to the home screen with a shortcut.

## 2.2.2

- Tailscale: the app no longer gives up after 8 s while the tunnel to the node is still being set up. The node's first answer is awaited for up to 25 s and other requests over Tailscale for at least 15 s, so the "Node does not respond" error on the first connect and false link drops when the tunnel stalls for a moment are gone.

## 2.2.1

- The home-screen widget is smaller: it can be resized down to one row (it had a large minimum height) and no longer has a title line.

## 2.2.0

- **Scan QR codes:** adding a contact or channel now works by scanning its QR code with the camera (or from a picture). The contact button (+) and *New channel* have a *Scan QR* button; a pasted `meshcore://` link works too.
- **Backup:** Settings › About › *Save a backup* writes nodes, contacts, messages, colours and settings to one file; *Restore from a backup* puts them back (useful for a new phone). The file contains passwords and Tailscale keys, keep it safe.
- **Message search:** menu (⋮) › *Search messages* finds text in all conversations of the node; tap a result to open the chat.
- **Low battery notice:** a notification when a node's battery drops below 15% (can be turned off in Notifications).
- **Readings:** new *Noise over time* chart (24 h / 7 days) and a *Readings* card in Settings that opens the screen.
- **Widget:** a home-screen widget shows every connected node with its battery and unread messages.
- Message menu › **ACK** now puts the answer into the message field, so you can edit it before you send it. It always goes out through the node that received the message.

## 2.1.0

- Settings are reorganised: the main screen is a short list of cards (Node, Radio, Contacts and messages, Notifications, Appearance and language, Connection and background, Device and maintenance, About), each opening its own page. New search field to find a setting quickly. *Restart node* is now in a separate danger zone. *Custom variables* that are on/off (e.g. GPS) are now switches.
- QR codes: *My contact QR* in Settings › Node, and a QR code under *Show channel key* (channel link with its key). Room servers and other contacts get *QR code* too. Each can be shared as a picture, saved to the gallery or copied as a link.

## 2.0.5

- Neighbouring repeaters: new map view (map icon in the top bar). Repeaters with a known location are drawn with their name, SNR and distance, coloured by signal strength, with a line from your node; tap one for details.
- Message menu (long press): new **ACK** for received channel and direct messages. It sends a short answer with the route the message came by (repeater names, hops, SNR); in a channel it mentions the author.

## 2.0.4

- Contact screen, *Path*: the discovered path (outgoing and incoming) and the Trace hops now show the repeaters' names instead of hash codes. A repeater that is not known is still shown by its hash.

## 2.0.3

- Node tags can now have up to five characters (was three). A tag's width follows its text, and in the node list all tags are as wide as the longest one.

## 2.0.2

- Node console: the history of typed commands and answers is kept (per node, also after restarting the app) until you clear it with the broom.
- Settings no longer shows the node's own telemetry (it is in the Readings screen).
- Settings: *Statistics* is now a submenu (opens a window), like *Contact permissions* and *Direct message retries*, instead of a long list in Settings.

## 2.0.1

- New **Node console** (Settings): text commands for the node you are connected to, in the usual CLI words: `get`/`set` (name, radio, tx, lat, lon, custom variables), `ver`, `vars`, `stats`, `clock sync`, `advert [flood]` and `reboot confirm`. The commands go to the node over the same link as the other settings, not over the air; `help` lists them.

## 2.0.0

- Several nodes at the same time: one node over the network (WiFi or Tailscale), one over USB and up to four over Bluetooth. Tap the node name at the top to switch between nodes, see their battery and unread messages, disconnect one or connect another. The same node is never connected twice.
- Every node has a colour and a short tag (given automatically, changeable by tapping it in the list). They show in the header, in the node list and on notifications; notifications of several nodes carry the node name, and the "Unread" chip covers all nodes.
- Settings → Connect at start-up: choose which saved nodes connect when the app starts. Settings → Sending to channels: when the same channel is on several connected nodes, choose which node sends (the open one, ask every time, or a default node). Direct messages always go through the node of the conversation.
- New Readings screen: tap the battery percentage at the top. Battery with a chart of the last 24 hours or 7 days (kept on the phone), noise, airtime, uptime, the node's sensors and packet counters, refreshed every half minute.
- The battery history stays on the phone for every node, and the chart can be opened without a connection: **Battery of nodes** on the connect screen lists the nodes that have kept readings (with the last reading and when it was taken).
- Direct messages: a late confirmation of an earlier attempt now counts as delivery.

## 1.3.2

- Direct messages: a delivered message no longer changes. If the confirmation arrived just as the app was preparing the next attempt, the message could afterwards be shown as sent by flood (or as not delivered).
- Wording fix in two command explanations (Croatian and Serbian).

## 1.3.1

- Direct messages: in Settings → Direct message retries you can now choose how many times an unconfirmed message is sent along the route (1–5) and then how many times as flood (0–5, 0 = never switch to flood). The default is 3 and 3, as before.
- The start-up screen now follows the phone's light or dark mode (it was always dark). The app itself already did so with the theme set to “System”, which is the default.
- Fixed: after switching a direct message to flood the app still thought the contact had a route, so the next message made extra flood attempts.

## 1.3

- Tailscale: every WiFi node now has its own Tailscale network, so you can use nodes in different tailnets. The WiFi / Tailscale tab lists your nodes, each showing its own network; tap a node to connect and it switches to that network by itself. Everything about a node, including its Tailscale sign-in, is edited in one place (✎). Two nodes in the same network can share one sign-in. The separate Tailscale screen is gone, and your existing sign-in is kept.
- Fixed: cancelling a connection while the local network was still being tried could leave the app stuck on "Starting Tailscale…".

## 1.2.9

- Direct chats: delivery time is shown in seconds (e.g. 12.345 s) instead of milliseconds, and "direct" under a message now reads "routed".

## 1.2.8

- Message path map: nodes are now always drawn at their real positions, at every zoom level. Nodes that stand very close together can overlap when the map is zoomed out; zoom in to tell them apart.

## 1.2.7

- **Message path map:** with "All" selected, every route is now visible. Nodes that stand close together are drawn a little apart so that none is hidden, and their names no longer cover each other. Zoom in and they return to their real places; zoom out and the gaps shrink together with the map.

## 1.2.6

- **Contact circle colour:** long press a contact and choose "Circle colour" to pick one of 16 colours, or go back to automatic.

## 1.2.5

- **Coordinates in messages** (e.g. 45.562095,18.648674) are now links. Tap one to choose where to open it: the app's map, Google Maps, Apple Maps (in the browser) or another app, or copy it.

## 1.2.4

- **Long press for help**: long press a command button (also in the list of all commands) to see what it does, what value it takes and what it shows. The same works for the buttons in contact details and in the message route window (Chat, Log in, Trace, Discover path, Route, Reset path, status, telemetry, contact actions). It replaces the ? icon, which was not visible.
- Fixed the description of the *region load* command.
- **Contact categories** are now ordered *All*, ⭐ (favourites), *Users* (previously *Chat*), then the rest.

## 1.2.3

- **Reply in direct messages**: long press a received message and pick *Reply*; the first few words of that message are quoted above your answer.
- **Message path map**: node and repeater names are shown under their symbols, as on the main map; your own node is the flashing dot.
- **Main map legend**: *My node* now has the same flashing dot as on the map. The dot is now the same size as the other node symbols.

## 1.2.2
- **Automatic adding of contacts** now has a limit on how far away a new contact may be: a slider with − and + buttons, from 0 hops (direct only) to 32, or no limit (the default). It applies to the categories that are switched on. The window is also more compact.
- **Show on top**: long press a contact to keep it at the top of the list, whatever the sort order (*Remove from top* undoes it). The other contacts stay ordered as before.
- TX power: every value can now be picked (some, such as 12, 16 and 18 dBm, were skipped). The same fix applies to the spreading factor and coding rate sliders.

## 1.2.1
- The project has moved to a new GitHub repository, [petelash/MeshOne-Go](https://github.com/petelash/MeshOne-Go). From this version the app checks for updates there. After installing it, tap *Check for updates* once to make sure you have the latest version.

## 1.2.0
- **Contact permissions**: one new screen in Settings → Contacts and privacy replaces the three telemetry rows. For basic telemetry, location and environment you choose *Nobody*, *Selected contacts* or *Everybody*; with *Selected contacts* you pick the contacts one by one, or all favourites or all contacts at once. The same screen controls who may send **remote commands (CLI)** to your node.
- **Command line for companions**: in a direct chat with a companion contact, the ⋮ menu has *Command line*. It works only if that contact allowed remote commands for you; if it does not answer, the app says so.
- **Editable command buttons** in the repeater / room server console: *Edit* opens a list of all remote commands to switch on as buttons, add your own, reorder and restore the defaults. Commands with an argument only fill in the beginning, dangerous ones ask first. Companions have their own button list.
- **Telemetry on the map**: a GPS reading now shows a small map with the position and a *Show on map* button, on a contact and in My telemetry. On the map you can refresh that position, or have it refreshed automatically every few seconds (you choose how often).
- **Trace on map** (⋮ menu on the main screen): tap repeaters on the map in order, reorder them in the list, see the total distance, and run a trace. The path is exactly as you draw it (the same repeater can be picked up to 2 times, for the way back). After the reply every leg shows its SNR, coloured by quality, and the round-trip time is shown; if the path does not complete, the map shows how far the link reaches. A warning appears when two repeaters on the path share the same first key byte.
- A **?** icon next to the Trace / Discover path buttons explains the difference between them.
- **The app is now called MeshOne Go** (it was MeshCore Go), so it is not mistaken for the official MeshCore app. The icon keeps the same design, with the new name and a white “GO” flag.
- On the maps, your node is a circle whose centre flashes red every second, with its name next to it; contact and repeater names are shown on the main map too. A button on both maps takes you to your location (the connected node's position, or the phone's GPS if the node has none).
- *Trace on map* has a **Stop** button, and *Clear* is now *Delete*.
- If the node reports a battery of 0 V or 0 %, the app says the battery is not connected.
- When you have opened a position from telemetry, *Stop following* on the map removes it and returns the map to normal.
- Telemetry readings are labelled without the channel in brackets: *Temperature:*, or *Temperature 1:*, *Temperature 2:* when there are several of a kind.
- The contact list now opens on the *Chat* filter instead of *All*.
- All new texts are translated into all eight languages.

## 1.1.9
- New languages: **Romanian**, **Bulgarian** and **Slovenian**. The language is now chosen from a drop-down list in Settings → Appearance. In these three languages a text that is not translated yet is shown in English.

## 1.1.8
- Small improvements.

## 1.1.7
- Direct messages are retried more before they are marked as failed. With the automatic route and a known path: 3 attempts along the path, then 3 as flood; with no known path: 3 attempts as flood straight away. Always flood sends 3 as flood, and a manual path 3 along it. The "not delivered" mark appears only after the last attempt.

## 1.1.6
- Settings → Notifications: each kind of notification can have its own sound and vibration – private messages, channels, mentions in channels, chat rooms, detected #channels and link to the node dropped. The sound is chosen from the phone's sounds (or none), and the vibration is the phone's own or none; "More in the Android settings" opens the phone's page for that kind of notification, where some phones offer other vibration patterns too. "Same sound and vibration for all" uses one setting for every notification.
- Settings → Contacts: the automatic adding switches for each contact type are now in their own window ("Automatic adding of contacts").
- A sound or vibration set earlier in the Android settings for the old "Messages" notifications is not carried over and has to be chosen again.

## 1.1.5
- Settings → Contacts: automatic adding of new contacts can be turned on or off separately for chat (companion) nodes, repeaters, room servers and sensors (also in Received adverts → automatic adding). Needs node firmware that supports it; with older firmware the single "manual adding" switch stays.
- **Delete contacts** (menu ⋮ → Delete contacts…): delete many contacts from the node at once – by type (chat, repeaters, room servers, sensors), keeping favourites or not, and all of them or only those not heard from in 1 week, 1 month, 3 or 6 months. The list shows which contacts will go and single ones can be left out; you confirm before anything is deleted, and deleting can be stopped. Message history stays on the phone.
- Settings → Appearance → Font opens its own list instead of showing every font on the page, and has eight more fonts built in: Open Sans, Montserrat, Poppins, Inter, Nunito, Raleway, Roboto Slab and Rubik. The phone's own fonts are still there.

## 1.1.4
- WiFi / Tailscale: the app now notices when the link to the node silently drops (no internet, Tailscale path down, node without power). The battery query it already sends every minute doubles as a link check: if the node does not answer twice in a row, the link is treated as lost, just like with Bluetooth – the "link to the node dropped" notification is shown (if turned on) and the app reconnects by itself. When the phone switches networks, the link is checked right away.

## 1.1.3
- Connect → WiFi / Tailscale: a new card, **Use your node from anywhere**, describes the MeshCore Tailscale Companion firmware, which builds the Tailscale VPN into the node itself (no extra computer at home, no port forwarding, no public IP). It has buttons to open the web flasher and to share its link, since the flasher runs on a computer (Chrome or Edge).

## 1.1.2
- **Unread messages**: when you open a chat with unread messages, it opens at the first unread one, marked by a line with "Unread messages". Scroll down to the newer ones yourself; a new message moves the list down only when you are already at the bottom.
- "Proslijedilo repetitora" (repeaters that forwarded your message): the number is red while no repeater has forwarded the message and green from one up.

## 1.1.1
- **Channel order**: hold a channel in the Channels tab and drag it up or down to change the order. Holding without moving still opens the channel menu, which now also has **Restore original order**.
- The order is changed and saved **only in the app**, separately for each node, and stays after reconnecting and restarting the app. Nothing is written to the node: the channels keep their slots on the node, and other apps connected to the same node keep their own order.
- **Bluetooth search** shows two lists: **In range** (nodes found by the scan, strongest signal first, with signal bars and dBm, marked *saved* or *new*) and **Saved – not in range** (paired or saved nodes the scan did not find, greyed out but still tappable). The search starts by itself when the Bluetooth tab opens, and saved Bluetooth nodes are no longer listed twice. The signal shown is smoothed (median of the last readings), so the bars no longer flicker, and Bluetooth nodes paired only in Android can also be removed from the list (with a shortcut to the Bluetooth settings to unpair them).
- Saved nodes (WiFi, Tailscale, USB and Bluetooth) no longer have a delete icon: hold a node to remove it, and the app asks for confirmation first.
- Fixed: removing a node the app was still connecting to did not stop the attempts, and Cancel right after start-up could be undone by the background service starting the connection again.
- Fixed: "Proslijedilo repetitora" (repeaters that forwarded your message) stayed at 0 on a channel that exists in more than one slot with the same key, e.g. a second "Public" used with a scope.
- Croatian and Serbian wording: "heard" (čuti) is replaced everywhere, e.g. "Zadnje detektirani", "Detektirani kanali koje nemaš", "Detektiran je kanal …", "Proslijedilo repetitora: N" and "Tvoj signal kod repetitora".

## 1.1.0
- **Hungarian** language (Settings → Appearance → Language → Magyar).
- **Heard #channels you don't have**: the app recognises traffic on #channels that are not added (a built-in list of common channel, city and region names, your own names and channels mentioned in messages) and notifies once per channel, with **Add** and **Don't notify again** buttons. The same channels are listed at the top of the Channels tab, so you add only the ones you want.
- Settings → Notifications: turn these notifications on or off, add your own channel names to watch, and reset the channels you silenced.
- Settings → About: a **Changelog** link under the app version opens the changes of that version.
- Adding and removing a channel is now instant (the app no longer re-reads every channel slot from the node).
- Icon descriptions read by screen readers now follow the selected language.
- Fixed: the sensor contact type was shown as "Sensor" in Croatian and Serbian.

## 1.0.9
- Neighbour repeaters: signal status for each repeater – quality (excellent / good / weak / very weak) with SNR and RSSI, how well the repeater hears you, distance, and average / lowest / highest SNR.
- Neighbour repeaters: sort by last heard, strongest signal or nearest.
- Neighbour repeaters that are not contacts yet can be added with one tap (or all at once); the app first asks the repeater for its full name.
- A short (1-byte) code is merged with the repeater already identified by a longer code; when it still fits several repeaters, tapping the question mark explains which ones, nearest first.

## 1.0.8
- New **Neighbour repeaters** screen in the ⋮ menu (below Received adverts): the repeaters your node hears directly, with full names when known, SNR, RSSI, when each was last heard and how many packets came through it. The refresh button asks the repeaters in range to answer.

## 1.0.7
- Send advert button: a short press sends a zero-hop advert, a long press sends a flood advert.
- Tailscale → Devices in the tailnet: tap a device to connect to the MeshCore node on it (asks for confirmation first; the TCP port can be changed, default 5000).

## 1.0.6
- The number of new received adverts is shown only next to "Received adverts" in the ⋮ menu, no longer on the menu icon.

## 1.0.5
- Fixed notifications: the background connection service now always starts, so messages and notifications keep arriving after you leave the app.
- A chat left open in the background now notifies about new messages and keeps them unread until you return.
- Settings → Notifications warns when Android has notifications turned off for the app, with a shortcut to turn them on.

## 1.0.4
- Send advert button uses the ((•)) symbol, like the original app.
- Contact search opens from the top bar (magnifier icon) instead of a permanent search field.
- Received adverts moved to the ⋮ menu, with a counter of new nodes.

## 1.0.3
- The connection notification shows the node's battery and, over Bluetooth, the signal strength (over WiFi: LAN or Tailscale) instead of the Bluetooth address.
- The connection notification no longer adds an unread badge to the app icon.

## 1.0.2
- The search field looks like the category buttons below it (same outline and rounded corners, compact height) and has a clear button.

## 1.0.1
- **Discover regions in range** – when choosing a region scope (default or per channel), the app asks the repeaters in direct range which regions they serve and lets you pick one with a tap.

## 1.0.0 – first stable release
- Channel icons as in the original MeshCore app: ((•)) for Public, # for hashtag channels, a lock for private channels.

## 0.9.9
- Links in messages are underlined and open in the browser.
- Settings → Radio → **Path hash size** (1, 2 or 3 bytes per hop, stored on the node).
- Radio settings offer **all 48 regional presets**.
- TX power can no longer be set below 1 dBm.
- Notifications show only the MeshCore Go icon.

## 0.9.8
- Fixed the update check.
- Settings → About → **Licence**: MIT licence and the open-source components used.

## 0.9.6
- **In-app updates**: the app checks for new versions once a day and offers download and install (can be turned off).

## 0.9.5
- Contacts whose name ends with an emoji or flag get that emoji as their icon.
- Long-press a contact → **Contact icon**: automatic, 1 letter, 2 letters or any emoji.

## 0.9.1 – 0.9.4
- Each contact category (All, Chat, Repeaters, Chat rooms, Sensors, Favourites) can be sorted: favourites first, latest activity, A–Z or last heard. Long-press the category to change the order; the order is remembered per category.
- "Favourites first" lists favourites and then everyone else alphabetically.
- Better visibility of switches in the AMOLED theme.

## 0.9.0
- **Region scope**: default scope stored on the node and an individual scope per channel (default, no scope or a chosen region).
- **Notification settings**: direct messages, channels, chat rooms, mentions only, link-lost alert, sound and vibration.
- Per channel notifications: all messages, mentions only or muted. Contacts can be muted. Every message notification has a **Mute** button.
- New languages: **Serbian** and **German** (along with Croatian and English).

## 0.8.7
- **AMOLED theme** with the backgrounds of the original MeshCore app.

## 0.8.6
- The repeater `neighbors` command shows names, time and SNR instead of key prefixes.

## 0.8.5
- When a message arrived over several routes, the map shows **all routes at once in different colours**, with a legend.

## 0.8.3 – 0.8.4
- **Path on map** also for your own direct messages and your own channel messages.

## 0.8.2
- Every sent direct message shows how it went out: direct or flood, and which attempt.

## 0.8.1
- Long-press a contact: add to / remove from favourites, rename, delete.

## 0.7.9 – 0.8.0
- More compact lists (contacts, channels, settings, received adverts).

## 0.7.4 – 0.7.8
- **Received adverts** screen (like Discover in the original app): nodes heard by your node, filters by type, details, one-tap add, automatic adding on/off.
- With manual adding on, new adverts are no longer added to contacts automatically.
- "Heard by repeaters" counter under your channel messages.

## 0.7.1 – 0.7.3
- **Unread** button: shows how many conversations have unread messages and takes you straight to the newest one.
- Message path on the map drawn as a red dashed line with direction arrows.
- Layout fixes for Android 15 (no empty gaps above lists).

## 0.7.0
- Number of repeaters that heard your channel message, with the list of repeaters and their SNR.
- Long-press a message: reply (@mention), copy, path on map, resend, delete.
- **Message path on the map**: the repeaters a message travelled through.
- **DM route control**: automatic, always flood or a manual path through chosen repeaters.

## 0.6.0
- **Remember password** option for repeater and room server login (stored only on the phone).
- Notifications use the app icon.

## 0.5.0
- Official MeshCore node symbols on the map, coloured by how recently the node was heard.

## 0.4.0
- New app icon.
- **English** language (switch in Settings, along with Croatian).
- Author information in Settings → About.

## 0.3.0
- **Automatic connection route**: at home the app connects directly over WiFi, away from home through Tailscale – nothing to switch manually.
- Simple, round node symbols on the map.

## 0.2.0
- The app is now called **MeshCore Go**.
- Connect to nodes **over the local network without Tailscale, over Bluetooth LE and over USB**.
- Separate map symbols for companions, repeaters, room servers and sensors.
- Adjustable **font size** and choice of fonts.
- **Always running in the background**: ignores battery optimisation, keeps the link to the node and **reconnects automatically** (each can be turned on or off).

## 0.1.0 – first version
- Android MeshCore client with **Tailscale built in**: no separate Tailscale app or system VPN is needed. Sign in with a Tailscale auth key or through the browser.
- Connection to a WiFi companion node over TCP, through your tailnet.
- Contacts, channels and direct messages with delivery receipts; room servers.
- Repeater administration: login, status, trace and CLI console.
- Map of nodes.
- Layout and flow like the original MeshCore app (Contacts, Channels, Map, Settings), in its own design.

---

<a id="hrvatski"></a>
# Popis promjena (hrvatski)

Sve važnije promjene u MeshOne Go za korisnike, od najnovije.

## 2.6.6

- **Senzorima se upravlja kao i repetitorima:** na ekranu kontakta senzora sada postoji „Otvori upravljanje”, s telemetrijom, naredbenom linijom i postavkama (naziv, radio, pozicija, sat, intervali adverta, admin lozinka, restart i drugo). Nudi se samo ono što firmware senzora podržava.
- **Prijava na senzor bez lozinke** radi kad senzor već poznaje tvoj node, npr. kao admina.
- Brzi gumbi naredbene linije odvojeni su za senzore, s naredbama za priključene senzore i digitalne izlaze.
- **Prekidač za GPS udaljenih nodeova:** GPS repetitora, sobe ili senzora kojim upravljaš uključuješ i isključuješ u njegovim Postavkama, bez upisivanja naredbi. Za companion koji ti dopušta udaljene naredbe prekidač je iznad naredbenog retka.

## 2.6.5

- **Isprobaj bez uređaja:** na ekranu za spajanje je probni node s izmišljenim kontaktima, porukama i repetitorima. Radi bez uređaja i bez interneta, a ništa se ne šalje. Za prijavu na njegove repetitore vrijedi svaka lozinka.

## 2.6.4

- Prilagođeno Androidu 16 i mobitelima sa 16 KB memorijskim stranicama.
- Link na politiku privatnosti u Postavke, O aplikaciji.

## 2.6.3

- **TX duty cycle nakon restarta:** vrijednost za zadnji sat mogla je biti puno previsoka, uz lažnu obavijest o zakonskoj granici, ako se repetitor restartao u zadnjih 7 dana. Aplikacija je očitanje uspoređivala s onim prije restarta. Vrijednost se sada slaže s grafom.
- Skala TX grafa više ne ide ispod nule.
- **Telemetrija:** uz napon nodea stoji i postotak baterije, a gumb „Kopiraj koordinate” kopira njegov GPS položaj.
- **Vrijeme GPS pozicije u telemetriji:** za repetitor, sobu ili senzor s firmwareom 1.19 ili novijim, na kojem si prijavljen kao admin, sada piše i kad je GPS očitao tu poziciju („GPS očitan prije 12 min”). To je jedan kratki upit više. Karta to pokazuje i za node koji pratiš. Tvoj vlastiti companion pita se izravno dok je spojen na aplikaciju, a inače preko radija, ako dopušta udaljene naredbe (CLI) nodeu s kojeg pitaš.
- **Udaljene naredbe companionu** slale su se u obliku koji on ne izvršava; ispravljeno.
- **Karta, kad je GPS tvog nodea isključen ili nema fixa:** točka je siva i pokazuje koliko je pozicija stara („GPS isključen · prije 3 h”). Zadnja pozicija i njezino vrijeme pamte se na mobitelu.
- **Lijepljenje predugog teksta** više ne ostaje bez učinka: pojavi se cijeli tekst s crvenim brojačem, a slanje čeka dok ga ne skratiš. Isto vrijedi za podatke o vlasniku repetitora.

## 2.6.2

- **TX duty cycle zadnjeg sata** za repetitore u Mojim repetitorima i sobama: ekran uređaja, popis i widget pokazuju koliko je repetitor emitirao u zadnjem satu, umjesto prosjeka od paljenja. Postaje narančast i crven kako se približava zakonskoj granici (10 % na 869,4–869,65 MHz, 1 % drugdje u 868 MHz), a kad je prijeđe, stiže obavijest.
- **Graf TX-a:** poseban graf TX duty cyclea ispod grafa baterije, sa zakonskom granicom kao isprekidanom crtom. Crta postavljena na jednom grafu stoji i na drugom.

## 2.6.1

- Manje dorade teme Glass.

## 2.6.0

- **Dvije nove teme** u Postavkama, pod Izgled: **Aurora** (prozirne plohe iznad mekih svjetala u boji) i **Glass** (kartice od prozirnog stakla sa svijetlim rubom na tamnoj petrolej pozadini s mekim svjetlima u boji, s plavim naglaskom). U obje donja traka lebdi, a redovi popisa su kartice.
- **Poruke ostaju uz svoj kanal:** kad je drugi kanal dobio isto mjesto na nodeu, prikazivao je poruke prethodnog. Poruke, scope i postavka obavijesti sada prate kanal, i kad se kanali mijenjaju iz druge aplikacije.
- **Dodavanje kanala više ne može prepisati postojeći:** ako node nije odgovorio za neko mjesto kanala, aplikacija ga je smatrala slobodnim. Sada prvo provjeri na nodeu.

## 2.5.19

- **Crte na grafovima:** dodirni graf baterije ili povuci po njemu da postaviš crtu na očitanje i vidiš vrijeme, napon i postotak. Druga crta označava razdoblje: koliko je trajalo, promjena te najniže i najviše očitanje. Obje crte možeš povlačiti, a razdoblje uvećati. Isto rade i grafovi šuma i SNR-a. Baterija je u Očitanjima sada preko cijele širine.

## 2.5.18

- **Redoslijed nodova:** kad je spojeno više nodova, u popisu nodova drži node i povuci ga da promijeniš redoslijed. Oznake nodova u zaglavlju prate isti redoslijed, a on se pamti i za sljedeće spajanje.

## 2.5.17

- **Koliko je daleko pošiljatelj adverta:** primljeni adverti sada pokazuju broj hopova do pošiljatelja („izravno” kad je u dometu). Pokazuju i udaljenost i smjer od tvog nodea, kad oba imaju lokaciju, te signal (SNR, RSSI) na tvom nodeu. U detaljima su putanja kroz imenovane repetitore i broj različitih putanja kojima je advert stigao.
- **Animacija hopova:** u detaljima adverta točka putuje od pošiljatelja kroz svaki repetitor do tebe, a brojač hopova raste.
- **Advert na karti:** gumb „Na karti” prikazuje položaj pošiljatelja i sve putanje kojima je advert stigao, s istom animacijom kao putanje poruka.
- **Filter „Izravni domet”** u primljenim advertima.
- Hopovi se bilježe samo za adverte primljene od ove verzije, dok je aplikacija spojena.

## 2.5.16

- Manja poboljšanja.

## 2.5.15

- **Trace do repetitora bez poznate putanje:** kad kontakt nije imao spremljenu putanju („Flood”), Trace je išao samo do izravnih susjeda, pa repetitor do kojeg se dolazi preko drugih repetitora nikad nije odgovorio. Trace sada prvo otkrije putanju (ili uzme upravo otkrivenu) i mjeri njome.
- **Otkrij putanju sprema putanju:** uz automatsku rutu otkrivena putanja sada se sprema na node, pa je koriste poruke, prijava i Trace. Firmware otkrivenu putanju samo javi, a ne sprema je.

## 2.5.14

- **TX duty cycle spojenog noda:** zaglavlje uz bateriju sada prikazuje „TX x %”: koliko je vremena node odašiljao u zadnjih sat vremena (koliko ga je aplikacija pratila; na početku prosjek od paljenja). Postaje narančast od pola EU granice za frekvenciju noda (10 % na 869,40–869,65 MHz, 1 % drugdje na 863–870 MHz) i crven od 80 % granice. Čita se svake minute preko veze s nodom, ne preko radija.
- **„TX duty cycle” u Očitanjima:** kartica s vrijednošću, trakom prema granici i brojkama za 10 minuta, zadnji sat i od paljenja.
- **Repetitori:** ekrani statusa i administracije repetitora prikazuju i TX / RX od paljenja u postotku; „Moji repetitori i sobe” prikazuju nedavni TX duty cycle, izračunat iz zadnje dvije provjere, umjesto prosjeka od paljenja.
- **Brisanje poruka:** Postavke → Kontakti i poruke ima novi odjeljak „Brisanje poruka”: brisanje svih DM poruka, svih poruka kanala ili svih poruka spremljenih u aplikaciji za odabrani node, svako uz potvrdu koja kaže koliko će ih se obrisati. Na nodu se ništa ne mijenja.
- **Zaglavlje VPN noda:** duga adresa više ne ostavlja rupu prije baterije, nego se skrati s „…”.

## 2.5.13

- **GPS noda:** kad spojeni node ima GPS, „Lokacija nodea” ima prekidač za uključivanje i isključivanje te razumljivo stanje (npr. „štedni način · spava za 6 min · nema fixa · 0 satelita · zadnja sinkronizacija 20:46”, po lokalnom vremenu).
- **GPS pozicija i objavljena lokacija jasno odvojene:** GPS pozicija (gdje je node stvarno, iz telemetrije) i objavljena lokacija (što node šalje u advertima i vide drugi) mogu se razlikovati jer ih firmware ne usklađuje uvijek. Dijalog lokacije sada ih prikazuje u dva bloka: GPS pozicija se čita pri otvaranju, uz „Prikaži na karti” i „Objavi ovu lokaciju” (prepiše je u objavljenu), a kad se razlikuju piše npr. „Razlikuje se od GPS pozicije za 9,8 km”. Red „Lokacija” u postavkama noda tada prikazuje obje.
- **Jedna točka mog noda na karti:** točka mog noda i gumb dolje desno sada koriste GPS poziciju kad je ima; objavljena lokacija na drugom mjestu dobiva malu sivu oznaku spojenu crtkanom linijom („Objavljena lokacija, ovo vide drugi”).
- **GPS nodovi na karti:** gumb „GPS nodovi” nabraja tvoj node (sa stanjem GPS-a) i kontakte čija je telemetrija sadržavala poziciju; odabirom se pozicija osvježi i node se prati, uz „Osvježi lokaciju” i automatsko osvježavanje. Dok pratiš svoj node, panel prikazuje stanje GPS-a i kad je pozicija očitana.

## 2.5.12

- **Animacija na traceu preko karte:** „Trace preko karte” sada ima iste kontrole animacije kao pregled rute poruke: pokreni, pauza, korak po korak, zaustavi i snimi video. Točka putuje dionicu po dionicu, karta je prati, a SNR oznake pojavljuju se kako koja dionica završi.
- **Pretraživanje repetitora za ručnu rutu:** kad dodaješ repetitor u ručnu rutu (za DM ili prema repetitoru), popis se otvara s poljem za pretraživanje; traži se po imenu (sa ili bez kvačica) ili po hexu. Popis nakon odabira ostaje otvoren, pa se može dodati više repetitora zaredom, i prikazuje dosad složenu rutu.
- **Repetitori s istim hashom:** ruta sadrži samo prvi bajt ključa repetitora, pa ga dva repetitora mogu dijeliti (npr. `fb`). Aplikacija sada pamti koji si odabrao i prikazuje njegovo ime, zajednički hash označava crveno na popisu i u ruti te objašnjava da poruku može proslijediti bilo koji od tih repetitora.
- **Vrsta rute uz putanju:** zaglavlje chata i ekran kontakta sada uvijek pokazuju je li ruta automatska, uvijek flood ili ručna putanja.

## 2.5.11

- **Konzola noda šalje svaku naredbu nodu:** svaki redak upisan u konzolu noda sada ide doslovno u CLI spojenog noda (MeshCore 1.18+ preko Bluetootha ili USB-a), pa rade i naredbe custom firmwarea poput `get radio.rxps`, a prikazuje se odgovor samog noda. Na starijem firmwareu konzola i dalje sama prevodi uobičajene naredbe, a `get <varijabla>` / `vars` svježe čitaju prilagođene varijable s noda.

## 2.5.10

- **Postotak baterije kao u originalnoj aplikaciji:** postotak se sada računa linearno od 3,0 V (0 %) do 4,2 V (100 %), isto kao u originalnoj MeshCore aplikaciji; prije je počinjao od 3,3 V i pokazivao premalo. Alarmi baterije u postocima sada se javljaju pri nižem naponu, pa provjeri svoje granice.

## 2.5.9

- **Jasnija greška kod dijeljenja kontakta:** kad node ne može podijeliti kontakt preko mesha, aplikacija sada javlja da node nema spremljen advert tog kontakta i predlaže dijeljenje kartice ili QR-a, umjesto pogrešne poruke „popis je pun“.

## 2.5.8

- **Brojevi na uređaju:** u Postavke → Uređaj i održavanje → O uređaju sada piše koliko kontakata i kanala ima na uređaju, npr. 187 / 350 i 3 / 40.

## 2.5.7

- **Poruka uz detektirani kanal:** kad se detektira #kanal, poruka zbog koje je detektiran sprema se u taj kanal čim ga dodaš, pa vidiš zašto je detektiran.

## 2.5.6

- **Šum u widgetu:** široki widget *Moji repetitori i sobe* i popis u aplikaciji sada uz SNR i TX pokazuju i šum. Baterija je premještena pod ime, pokraj vremena očitanja.

## 2.5.5

- **Snimanje animacije rute:** gumb s kamerom na karti rute pušta animaciju od početka, snima je kao oštar i gladak video (s oznakom skoka i repetitora, a ispod karte su ispisane sve rute s karte, svaka označena kako napreduje njezina točka, i repetitori bez položaja, s označenim mjestom do kojeg je poruka stigla) i na kraju otvara dijeljenje.
- **Odgovori u DM nudi odabir kontakta:** kad autor poruke u kanalu nije u kontaktima pod točno tim imenom, otvara se popis kontakata, najsličnija imena prva, s poljem za traženje.
- **Grafikoni SNR-a i šuma:** uređaj u *Moji repetitori i sobe* sada uz bateriju pokazuje SNR i šum kroz zadnja 24 sata ili 7 dana.
- **Tihi sati za nadzor:** u postavkama nadzora odaberi sate u kojima se njegove obavijesti ne oglašavaju; što se u međuvremenu dogodilo stiže kao jedna obavijest kad završe.
- **Node zauzet:** kad node javi da trenutno ne može poslati (red je pun), aplikacija pričeka nekoliko sekundi i pokuša još jednom, a ako je i dalje zauzet, to jasno napiše.
- Imena repetitora izvan vidljivog dijela karte više se ne crtaju uz njezin rub (pojavljivala su se prije nego bi točka stigla do njih), a imena više ne skaču s jedne strane na drugu dok se karta pomiče.
- **Upravljanje animacijom rute:** dok točka putuje, popis ruta ispod karte istodobno na svim rutama označava mjesto do kojeg je poruka stigla; pauza i nastavak, korak po jedan skok naprijed ili natrag (i prije pokretanja: karta se približi početku i čeka sljedeći korak), a oznaka u kutu pokazuje broj skoka i ime repetitora do kojeg je točka stigla.
- **Na napajanju bez baterije:** novi prekidač na svakom repetitoru i room serveru. Kad je uključen, baterija se nigdje ne prikazuje i nema alarma za bateriju; na popisu i u widgetu na njezinom je mjestu simbol utikača.
- **Redoslijed mojih repetitora i soba:** novi gumb na popisu otvara uređivanje redoslijeda: uređaj povučeš za ručku ili pomakneš strelicama. Widget i provjere odmah prate novi redoslijed.
- **Ručna provjera ide preko Nadzornog noda:** osvježavanje u *Moji repetitori i sobe* i na uređaju sada radi kao u widgetu: samo preko Nadzornog noda kad je odabran, uz kratku poruku kad nije spojen ili nema kontakt.

## 2.5.4

- **Animirana putanja poruke:** karta se najprije približi početku pa tek onda točka krene, animacija je 20% brža, a gdje su repetitori gusto raspoređeni karta se više približi.
- **Odgovori u DM:** dugi pritisak na poruku u kanalu sada nudi i *Odgovori u DM*, što otvara privatni razgovor s autorom s citiranom porukom.

## 2.5.3

- **Animirana putanja poruke:** karta putanje poruke ima gumb za pokretanje. Dodir iscrtava putanju hop po hop onako kako je poruka išla, s točkom koja putuje od pošiljatelja do primatelja, a karta je prati i približava se gdje su repetitori gusto, a udaljava na dugim hopovima; kad ima više ruta, sve idu istovremeno. Ponovni dodir zaustavlja animaciju. Bez toga karta izgleda kao i prije.

## 2.5.2

- **Osvježavanje iz widgeta uvijek ide preko Nadzornog noda:** ikona osvježavanja u widgetu sada šalje provjeru samo preko Nadzornog noda. Ako nije spojen ili nema taj uređaj među kontaktima, kratka poruka to kaže umjesto da se koristi neki drugi node. Bez odabranog Nadzornog noda radi kao prije.
- **Odabir noda u zaglavlju:** kratke oznake svih nodova uvijek stoje zajedno lijevo, a dodir na oznaku prebacuje na taj node. Odabrani node je zaokružen, a njegovo ime, veza i baterija pišu desno od oznaka.

## 2.5.1

- **Moji repetitori i sobe složeni kao widget:** jedan redak po uređaju s imenom i vremenom zadnjeg očitanja ispod njega, ikonom osvježavanja, SNR-om, TX airtimeom i baterijom, sve u poravnatim stupcima. Uređaj koji ne odgovara u stupcu baterije pokazuje vrijeme od zadnjeg odgovora.

## 2.5.0

- **Upravljanje repetitorima i sobama preuređeno kao u originalnoj aplikaciji:** na kontaktu repetitora ili sobe *Otvori upravljanje* otvara zaslon s tri kartice: *Status* (zatražiš ga ikonom osvježavanja), *Naredbena linija* (s gumbima koje možeš uređivati) i *Postavke*.
- **Postavke:** naziv i javni ključ, radio (frekvencija, širina pojasa, SF, CR) i popis alata: podaci o vlasniku, advert, intervali adverta, pozicija, sinkronizacija sata, admin i guest lozinka, ključ identiteta, regije, susjedi, mrežne postavke (flood hopovi, otkrivanje petlji), način ponavljanja, telemetrija, restart i verzija. Uređaj se pita tek kad dotakneš ikonu osvježavanja, pa je promet u mesh mreži mali. Prijava kao gost prikazuje samo ono što gost smije vidjeti.
- **Prijava i pitanja repetitoru rade kao direktna poruka:** prvo spremljena ruta, onoliko puta koliko je zadano u *Ponovnim pokušajima direktnih poruka*, zatim flood, isti broj puta; u zraku je samo jedno pitanje po uređaju. Odbijena prijava staje odmah. Traka za prijavu pokazuje koji je pokušaj u tijeku, a greška kaže zašto (repetitor ne odgovara, node ne može poslati ili je repetitor odbio naredbu).
- **Upravljanje više ne traži prijavu na ulazu:** zaslon se odmah otvori, a traka na vrhu nudi *Prijava* ili *Gost* samo kad nisi prijavljen.
- *Postavke ponavljanja* sada se zove *Funkcija repetitora*.
- ACK odgovor sada nosi rutu: za direktnu poruku to je obrnuta ruta tvog nodea prema kontaktu, a za poruku koja je stigla floodom barem broj skokova koji je node izbrojio, umjesto 0.
- Susjedi repetitora prikazuju se kao tvoji susjedni repetitori (kvaliteta signala, SNR, udaljenost, vrijeme).
- Upravljanje regijama prikazuje regije kao stablo: dodaj regiju unutar odabrane nadređene, flood se uključuje i isključuje jednim dodirom, uklanjanje traži potvrdu. Promjene se odmah spremaju na repetitor.

## 2.4.3

- **Widget *Moji repetitori i sobe*:** ispod svakog naziva sitno piše vrijeme zadnjeg očitanja tog uređaja (s datumom ako nije od danas). Redovi su malo zbijeniji da sve stane.

## 2.4.2

- **Firmware u postavkama nodea:** Postavke › Node prikazuje firmware koji je na nodu (verzija, datum izrade, protokol) i model uređaja; dodir ga kopira.

## 2.4.1

- **Grafovi s vremenom i vrijednostima:** graf baterije i šuma ispod sebe prikazuje vrijeme početka, sredine i kraja (s datumom kad graf obuhvaća više od jednog dana), a uz gornju i donju isprekidanu crtu piše njihova vrijednost.

## 2.4.0

- **Moji repetitori i sobe** (izbornik › *Moji repetitori i sobe* ili *Dodaj u moje* na kontaktu repetitora ili room servera): popis tvojih repetitora i room servera sa stanjem, baterijom i signalom, koje aplikacija sama provjerava.
- **Nadzorni node:** biraš jedan spremljeni node na fiksnom mjestu (npr. onaj preko Tailscalea). Samo on šalje automatske provjere; dok nije spojen, provjere čekaju, a nakon dva sata dobiješ jednu obavijest.
- **Ravnomjerne provjere:** interval je jedan krug kroz sve uređaje i dijeli se na njih, pa 60 min i 5 uređaja znači jedan upit svakih 12 minuta i u eteru je uvijek samo jedan upit. Dodavanje ili uklanjanje uređaja preračuna raspored.
- **Stranica uređaja:** baterija, RSSI/SNR, šum, uptime, airtime, paketi i greške, graf baterije za 24 h / 7 dana, ruta s nadzornog nodea i admin naredbe (susjedi, advert, sinkronizacija sata, verzija, reboot, CLI). Ručno osvježavanje i naredbe mogu ići preko bilo kojeg spojenog nodea koji ima taj kontakt.
- **Rute:** po uređaju *Auto*, *Flood* ili *Ručna* (repetitore biraš sam, uz ponuđene susjede zadnjeg skoka). Kad ručna ruta dvaput zaredom ne odgovori, dobiješ obavijest, sljedeća provjera ide floodom, a pronađena putanja sprema se kao nova ruta.
- **Alarmi po uređaju:** baterija ispod praga, bez odgovora N provjera zaredom i otkriven restart. Obavijesti imaju svoj kanal u Postavke › Obavijesti.
- **Novi widget *Moji repetitori i sobe*:** označiš uređaje koje prikazuje; prikazuje ih onoliko koliko stane u njegovu veličinu (širi widget dodaje SNR i TX airtime), a za ostale uređaje možeš dodati još widgeta. Mala ikonica za osvježavanje u svakom retku odmah provjerava taj uređaj. Vrijednosti stoje u poravnatim stupcima.
- **Nadzorni node prepoznaje se i po ključu ili imenu**, pa se računa kao spojen i kad je spojen preko drugog spremljenog unosa (USB, Bluetooth, druga adresa). Kad se ponovno spoji, provjere se same nastavljaju, raspoređene od vremena zadnje provjere.
- **Lozinke:** u svakom polju za lozinku (prijava, uređaji u nadzoru, Tailscale ključ) upravo upisano slovo nakratko se vidi, a oko desno prikazuje ili skriva cijelu lozinku.

## 2.3.4

- **Tailscale s ugašenim ekranom:** obavijest "Veza s nodeom je prekinuta" više ne iskače svakih par minuta. Provjera veze preko Tailscalea sada tunelu daje tri prilike u razmaku od 10 s da se probudi, a ako veza ipak padne, obavijest stiže tek kad node ni nakon dvije minute nije dostupan (aplikacija se u međuvremenu sama ponovno spaja).

## 2.3.3

- **Widget *Poruke, pregled*:** sada prikazuje same nepročitane poruke (do tri razgovora, najnovije prve, s brojem nepročitanih u svakom), a dodir na jednu otvara taj razgovor. Baterije su prikazane sa simbolom baterije, kao u widgetu Nodovi, kompaktno. Kad nema nepročitanih, samo to piše.
- **Obavijesti:** obavijest o poruci sada ima gumb *Odgovori* s poljem za pisanje, pa možeš odgovoriti na kanal ili kontaktu izravno iz obavijesti, bez otvaranja aplikacije. Odgovor ide kroz node s kojeg je poruka stigla. Gumb *Utišaj* je maknut iz obavijesti.
- **Utišan kontakt:** u razgovoru s utišanim kontaktom gore desno, prije ostalih ikona, stoji prekrižena zvonca (isti simbol kao u popisu kontakata).

## 2.3.2

- **Widget *Poruke, pregled*:** kad ima nepročitanih poruka, dodir odmah otvara tu nepročitanu poruku.
- **Widget kanala:** odabir drugog kanala preko *Uredi* sada stvarno mijenja prikaz widgeta (ostajao je stari kanal).

## 2.3.1

- **Widget *Nodovi, kompaktno*:** uz postotak je simbol baterije koji prati napunjenost. Dodir na naziv noda otvara aplikaciju na tom nodu, dodir na bateriju otvara njegova očitanja (telemetriju), a dodir na broj poruka otvara najnoviji nepročitani razgovor tog noda.
- **Widget *Nodovi, kartice*:** dodir na karticu otvara aplikaciju na tom nodu.
- **Widget kanala:** naslov glasi "Kanal: #naziv", ispod njega je razmak, a brzi odgovori izgledaju kao gumbi filtera u aplikaciji. Dodir na brzi odgovor prvo pita u malom prozoru "Poslati odgovor?" i šalje tek nakon potvrde. Izmjene brzih odgovora u Postavkama spremaju se same i odmah se vide u widgetu.
- Svi widgeti se mogu smanjiti na vrlo malu veličinu. Postavke › Widgeti › **Izgled widgeta:** prozirnost pozadine svih widgeta.

## 2.3.0

- **Više widgeta:** uz postojeći widget sada postoje *Nodovi, kompaktno* (jedan redak po nodu), *Nodovi, kartice* (traka baterije u boji i veza), *Poruke, pregled* (nepročitane i zadnja poruka) i *Kanal s odgovorom*.
- **Widget kanala:** pri dodavanju biraš node i kanal; widget prikazuje zadnje poruke tog kanala. Odgovoriš izravno iz widgeta: gumb *Odgovori* otvara mali prozor za tekst, a brzi gumbi jednim dodirom šalju gotov tekst. Poruka uvijek ide kroz node tog kanala.
- Postavke › **Widgeti:** uređivanje tri brza odgovora i prečaci za dodavanje widgeta na početni ekran.

## 2.2.2

- Tailscale: aplikacija više ne odustaje nakon 8 s dok se tunel prema nodu još uspostavlja. Prvi odgovor noda čeka do 25 s, a ostali upiti kroz Tailscale najmanje 15 s, pa nestaje "Node ne odgovara" pri prvom spajanju i lažni prekidi veze kad tunel na trenutak zastane.

## 2.2.1

- Widget na početnom zaslonu je manji: može se smanjiti do jednog reda (prije je imao veliku minimalnu visinu) i nema više naslovnog retka.

## 2.2.0

- **Skeniranje QR kodova:** kontakt ili kanal sada se dodaje skeniranjem QR koda kamerom (ili iz slike). Gumb kontakta (+) i *Novi kanal* imaju *Skeniraj QR*; radi i zalijepljeni `meshcore://` link.
- **Sigurnosna kopija:** Postavke › O aplikaciji › *Spremi sigurnosnu kopiju* sprema nodeove, kontakte, poruke, boje i postavke u jednu datoteku, a *Vrati iz sigurnosne kopije* ih vraća (korisno za novi telefon). Datoteka sadrži lozinke i Tailscale ključeve, čuvaj je na sigurnom.
- **Pretraga poruka:** izbornik (⋮) › *Pretraga poruka* traži tekst u svim razgovorima noda; dodir na rezultat otvara chat.
- **Obavijest o slaboj bateriji:** obavijest kad baterija noda padne ispod 15% (isključuje se u Obavijestima).
- **Očitanja:** novi graf *Šum kroz vrijeme* (24 h / 7 dana) i kartica *Očitanja* u Postavkama koja otvara zaslon.
- **Widget:** widget na početnom zaslonu prikazuje svaki spojeni node s baterijom i nepročitanim porukama.
- Izbornik poruke › **ACK** sada stavlja odgovor u polje za poruku, pa ga možeš urediti prije slanja. Uvijek se šalje preko noda koji je primio poruku.

## 2.1.0

- Postavke su preuređene: glavni ekran je kratak popis kartica (Node, Radio, Kontakti i poruke, Obavijesti, Izgled i jezik, Veza i pozadina, Uređaj i održavanje, O aplikaciji), a svaka otvara svoju stranicu. Novo polje za pretragu za brzo pronalaženje postavke. *Restartaj node* je sada u zasebnoj opasnoj zoni. *Prilagođene varijable* koje su uključeno/isključeno (npr. GPS) sada su prekidači.
- QR kodovi: *QR kod mog kontakta* u Postavke › Node te QR kod ispod *Prikaži ključ kanala* (poveznica kanala s ključem). Room serveri i ostali kontakti također imaju *QR kod*. Svaki se može podijeliti kao slika, spremiti u galeriju ili kopirati kao poveznica.

## 2.0.5

- Susjedni repetitori: novi prikaz na karti (ikona karte u gornjoj traci). Repetitori poznate lokacije crtaju se s imenom, SNR-om i udaljenošću, obojeni prema jakosti signala, s linijom od tvog noda; dodirom se otvaraju detalji.
- Izbornik poruke (dugi dodir): novi **ACK** za primljene poruke na kanalu i izravne poruke. Šalje kratak odgovor s putanjom kojom je poruka stigla (nazivi repetitora, hopovi, SNR); na kanalu spominje autora.

## 2.0.4

- Zaslon kontakta, *Putanja*: otkrivena putanja (odlazna i dolazna) i hopovi u Traceu sada prikazuju nazive repetitora umjesto hash kodova. Repetitor koji nije poznat i dalje se prikazuje svojim hashom.

## 2.0.3

- Oznake nodova sada mogu imati do pet znakova (bilo ih je tri). Širina oznake prati njezin tekst, a u popisu nodova sve su oznake široke kao najduža.

## 2.0.2

- Konzola noda: povijest upisanih naredbi i odgovora ostaje (po nodu, i nakon ponovnog pokretanja aplikacije) dok je ne obrišeš metlicom.
- Postavke više ne prikazuju telemetriju vlastitog noda (nalazi se na zaslonu Očitanja).
- Postavke: *Statistika* je sada podmeni (otvara prozor), kao *Dozvole kontakata* i *Ponavljanje direktnih poruka*, umjesto dugog popisa u Postavkama.

## 2.0.1

- Nova **Konzola noda** (Postavke): tekstualne naredbe za node na koji si spojen, uobičajenim CLI riječima: `get`/`set` (naziv, radio, tx, lat, lon, prilagođene varijable), `ver`, `vars`, `stats`, `clock sync`, `advert [flood]` i `reboot confirm`. Naredbe idu nodu istom vezom kao i ostale postavke, ne preko radija; `help` ih nabraja.

## 2.0.0

- Više nodova istodobno: jedan node preko mreže (WiFi ili Tailscale), jedan preko USB-a i do četiri preko Bluetootha. Dodir na ime nodea pri vrhu prebacuje između nodova, pokazuje njihovu bateriju i nepročitane poruke te omogućuje prekid jedne veze ili spajanje drugog nodea. Isti se node nikad ne spaja dvaput.
- Svaki node ima boju i kratku oznaku (dodijeljene su same, a mijenjaju se dodirom na popisu). Vide se u zaglavlju, na popisu nodova i na obavijestima; obavijesti više nodova nose ime nodea, a čip „Nepročitano” obuhvaća sve nodove.
- Postavke → Spajanje pri pokretanju: biraš koji se spremljeni nodovi spajaju kad se aplikacija pokrene. Postavke → Slanje na kanale: kad je isti kanal na više spojenih nodova, biraš koji node šalje (otvoreni, pitaj svaki put ili zadani node). Direktne poruke uvijek idu preko nodea razgovora.
- Novi zaslon Očitanja: dodirni postotak baterije pri vrhu. Baterija s grafom zadnjih 24 sata ili 7 dana (čuva se na mobitelu), šum, zauzetost zraka, vrijeme rada, senzori nodea i brojači paketa; osvježava se svakih pola minute.
- Povijest baterije ostaje na mobitelu za svaki node, a graf se može otvoriti i bez veze: **Baterija nodova** na zaslonu spajanja nabraja nodove koji imaju spremljena očitanja (sa zadnjim očitanjem i vremenom kad je zapisano).
- Direktne poruke: kasna potvrda ranijeg pokušaja sada se računa kao isporuka.

## 1.3.2

- Direktne poruke: prikaz isporučene poruke više se ne mijenja. Ako je potvrda stigla baš dok je aplikacija pripremala sljedeći pokušaj, poruka se nakon toga mogla prikazati kao poslana floodom (ili kao neisporučena).
- Ispravljen tekst u dva objašnjenja naredbi.

## 1.3.1

- Direktne poruke: u Postavke → Ponavljanje direktnih poruka sada biraš koliko se puta poruka bez potvrde šalje rutom (1–5), a zatim koliko puta floodom (0–5, 0 = bez prelaska na flood). Zadano je 3 i 3, kao i dosad.
- Zaslon pri pokretanju sada prati svijetli ili tamni način mobitela (dosad je uvijek bio taman). Sama aplikacija to je već radila uz temu „Sustav”, koja je zadana.
- Ispravljeno: nakon prelaska na flood aplikacija je i dalje mislila da kontakt ima rutu, pa je sljedeća poruka imala suvišne flood pokušaje.

## 1.3

- Tailscale: svaki WiFi nod sada ima svoju Tailscale mrežu, pa možeš koristiti nodove na različitim mrežama. Kartica WiFi / Tailscale prikazuje popis tvojih nodova, svaki sa svojom mrežom; odabirom noda aplikacija se sama prebaci na njegovu mrežu. Sve o nodu, uključujući Tailscale prijavu, uređuje se na jednom mjestu (✎). Dva noda na istoj mreži mogu dijeliti prijavu. Zasebnog zaslona Tailscale više nema, a postojeća prijava ostaje.
- Ispravljeno: prekidom spajanja dok se još isprobavala lokalna mreža aplikacija je mogla ostati na "Pokrećem Tailscale…".

## 1.2.9

- Privatni razgovori: vrijeme dostave prikazuje se u sekundama (npr. 12.345 s) umjesto u milisekundama, a ispod poruke umjesto "direktno" sada piše "rutom".

## 1.2.8

- Karta putanje poruke: nodovi su sada uvijek na stvarnim pozicijama, na svakom zumu. Nodovi koji stoje vrlo blizu mogu se preklapati kad je karta udaljena; približi kartu da ih razdvojiš.

## 1.2.7

- **Karta putanje poruke:** uz odabrano "Sve" sada se vide sve rute. Nodovi koji su blizu jedan drugome crtaju se malo razmaknuti da nijedan ne bude skriven, a imena im se više ne prekrivaju. Kad približiš kartu, vraćaju se na stvarna mjesta, a kad je udaljiš, razmak se smanjuje zajedno s kartom.

## 1.2.6

- **Boja kruga kontakta:** dugim pritiskom na kontakt odaberi "Boja kruga" i uzmi jednu od 16 boja ili vrati automatsku.

## 1.2.5

- **Koordinate u porukama** (npr. 45.562095,18.648674) sada su poveznice. Dodirom biraš gdje ih otvoriti: na karti aplikacije, u Google Maps, Apple Maps (u pregledniku) ili drugoj aplikaciji, ili ih kopiraš.

## 1.2.4

- **Objašnjenje na dugi pritisak**: dugim pritiskom na gumb naredbe (i na popisu svih naredbi) vidiš što radi, koju vrijednost prima i što pokazuje. Isto vrijedi za gumbe u detaljima kontakta i u prozoru za rutu poruka (Chat, Prijava, Trace, Otkrij putanju, Ruta, Reset putanje, status, telemetrija, radnje s kontaktom). To zamjenjuje ikonu ?, koja se nije vidjela.
- Ispravljen opis naredbe *region load*.
- **Kategorije kontakata** sada idu redom *Svi*, ⭐ (favoriti), *Korisnici* (prije *Chat*), pa ostale.

## 1.2.3

- **Odgovor na izravne poruke**: dugim pritiskom na primljenu poruku odaberi *Odgovori*; iznad tvog odgovora citira se nekoliko prvih riječi te poruke.
- **Putanja poruke na karti**: ispod simbola pišu imena nodova i repetitora, kao na glavnoj karti; tvoj node je treptajuća točka.
- **Legenda glavne karte**: *Moj node* sada ima istu treptajuću točku kao na karti. Točka je sada iste veličine kao simboli ostalih nodova.

## 1.2.2
- **Automatsko dodavanje kontakata** sada ima ograničenje koliko novi kontakt smije biti udaljen: klizač s gumbima − i +, od 0 hopova (samo izravni) do 32, ili neograničeno (zadano). Vrijedi za uključene kategorije. Prozor je i zbijeniji.
- **Prikaži na vrhu**: dugim pritiskom na kontakt zadržiš ga na vrhu popisa, bez obzira na redoslijed (*Ukloni s vrha* to poništava). Ostali kontakti redaju se kao dosad.
- TX snaga: sada se mogu odabrati sve vrijednosti (neke, npr. 12, 16 i 18 dBm, preskakale su se). Isto je popravljeno na klizačima za spreading factor i coding rate.

## 1.2.1
- Projekt se preselio u novi GitHub repozitorij, [petelash/MeshOne-Go](https://github.com/petelash/MeshOne-Go). Od ove verzije aplikacija ondje provjerava ažuriranja. Nakon instalacije jednom dodirni *Provjeri za ažuriranja* da potvrdiš da imaš najnoviju verziju.

## 1.2.0
- **Dozvole kontakata**: novi ekran u Postavke → Kontakti i privatnost zamjenjuje tri retka telemetrije. Za osnovnu telemetriju, lokaciju i okolinu biraš *Nikome*, *Odabrani kontakti* ili *Svima*; kod *Odabranih kontakata* biraš kontakte jedan po jedan, ili sve favorite odnosno sve kontakte odjednom. Isti ekran određuje tko smije slati **udaljene naredbe (CLI)** tvom nodeu.
- **Naredbeni redak za companione**: u izravnom razgovoru s companion kontaktom u izborniku ⋮ je *Naredbeni redak*. Radi samo ako je taj kontakt dopustio udaljene naredbe za tebe; ako ne odgovara, aplikacija to kaže.
- **Uredivi gumbi naredbi** u konzoli repeatera / chat sobe: *Uredi* otvara popis svih udaljenih naredbi koje možeš uključiti kao gumbe, dodati vlastite, preslagati i vratiti zadano. Naredbe s argumentom samo upišu početak, a opasne prvo traže potvrdu. Companioni imaju vlastiti popis gumba.
- **Telemetrija na karti**: GPS očitanje sada prikazuje malu kartu s položajem i gumb *Pokaži na karti*, na kontaktu i u Mojoj telemetriji. Na karti možeš osvježiti taj položaj ili ga automatski osvježavati svakih nekoliko sekundi (sam biraš koliko često).
- **Trace preko karte** (izbornik ⋮ na glavnom ekranu): dodiruj repetitore na karti redom, preslaži ih u popisu, vidi ukupnu udaljenost i pokreni trace. Putanja je točno onakva kakvu nacrtaš (isti repetitor možeš odabrati do 2 puta, za povratak). Nakon odgovora svaki dio putanje prikazuje SNR, obojen prema kvaliteti, te vrijeme obilaska; ako putanja ne prođe do kraja, karta pokazuje dokle veza dopire. Upozorenje se pojavi kad dva repetitora na putanji imaju isti prvi bajt ključa.
- Ikona **?** uz gumbe Trace / Otkrij putanju objašnjava razliku među njima.
- **Aplikacija se sada zove MeshOne Go** (prije MeshCore Go), kako se ne bi zamijenila sa službenom aplikacijom MeshCore. Ikona je istog dizajna, s novim nazivom i bijelom zastavicom „GO”.
- Na kartama je tvoj node krug čija sredina svake sekunde zatreperi crveno, s nazivom uz njega; na glavnoj karti vide se i nazivi kontakata i repetitora. Gumb na obje karte vodi te na tvoju lokaciju (položaj spojenog noda ili GPS mobitela ako node nema lokaciju).
- *Trace preko karte* ima gumb **Prekini**, a *Očisti* je sada *Obriši*.
- Ako node javlja bateriju od 0 V ili 0 %, aplikacija piše da baterija nije spojena.
- Kad otvoriš položaj iz telemetrije, *Prestani pratiti* na karti ga uklanja i vraća kartu u normalan prikaz.
- Telemetrija više ne piše kanal u zagradi: *Temperatura:*, odnosno *Temperatura 1:*, *Temperatura 2:* kad ima više istih podataka.
- Popis kontakata sada se otvara na filtru *Chat* umjesto *Svi*.
- Svi novi tekstovi prevedeni su na svih osam jezika.

## 1.1.9
- Novi jezici: **rumunjski**, **bugarski** i **slovenski**. Jezik se sada bira iz padajućeg izbornika u Postavke → Izgled. U ta tri jezika tekst koji još nije preveden prikazuje se na engleskom.

## 1.1.8
- Manja poboljšanja.

## 1.1.7
- Privatne poruke se prije oznake „Nije isporučeno” pokušavaju slati više puta. S automatskom rutom i poznatom putanjom: 3 pokušaja putanjom, pa 3 floodom; ako putanja nije poznata: odmah 3 pokušaja floodom. „Uvijek flood” šalje 3 puta floodom, a ručna putanja 3 puta tom putanjom. Oznaka „Nije isporučeno” pojavi se tek nakon zadnjeg pokušaja.

## 1.1.6
- Postavke → Obavijesti: svaka vrsta obavijesti može imati svoj zvuk i vibraciju – privatne poruke, kanali, spominjanja u kanalima, chat sobe, detektirani #kanali i prekid veze s nodeom. Zvuk se bira među tonovima mobitela (ili bez zvuka), a vibracija je zadana vibracija mobitela ili bez vibracije; „Više u postavkama Androida” otvara Androidovu stranicu za tu vrstu obavijesti, gdje neki mobiteli nude i druge uzorke vibracije. „Isti zvuk i vibracija za sve” koristi jednu postavku za sve obavijesti.
- Postavke → Kontakti: prekidači za automatsko dodavanje po vrstama kontakata sada su u vlastitom prozoru („Automatsko dodavanje kontakata”).
- Zvuk ili vibracija ranije postavljeni u Androidovim postavkama za stare obavijesti „Poruke” ne prenose se i treba ih ponovno odabrati.

## 1.1.5
- Postavke → Kontakti: automatsko dodavanje novih kontakata može se zasebno uključiti ili isključiti za chat (companion) nodeove, repetitore, chat sobe (room servere) i senzore (i u Primljeni adverti → automatsko dodavanje). Potreban je firmware nodea koji to podržava; sa starijim firmwareom ostaje jedan prekidač za ručno dodavanje.
- **Brisanje kontakata** (izbornik ⋮ → Obriši kontakte…): brisanje više kontakata s nodea odjednom – po vrsti (chat, repetitori, chat sobe, senzori), sa ili bez favorita, i svih ili samo onih koji se nisu javili 1 tjedan, 1 mjesec, 3 ili 6 mjeseci. Popis pokazuje koji će kontakti biti obrisani i pojedine možeš izostaviti; prije brisanja traži se potvrda, a brisanje se može prekinuti. Povijest poruka ostaje na mobitelu.
- Postavke → Izgled → Font otvara vlastiti popis umjesto da su svi fontovi na stranici, a ugrađeno je i osam novih fontova: Open Sans, Montserrat, Poppins, Inter, Nunito, Raleway, Roboto Slab i Rubik. Fontovi sustava ostali su.

## 1.1.4
- WiFi / Tailscale: aplikacija sada primijeti kad veza s nodeom tiho padne (nema interneta, prekinut Tailscale put, node bez struje). Upit za bateriju koji ionako šalje svake minute služi i kao provjera veze: ako node dvaput zaredom ne odgovori, veza se smatra prekinutom, kao i kod Bluetootha – prikaže se obavijest o prekidu veze (ako je uključena) i aplikacija se sama ponovno spaja. Kad mobitel promijeni mrežu, veza se provjeri odmah.

## 1.1.3
- Spajanje → WiFi / Tailscale: nova kartica **Koristi svoj node s bilo kojeg mjesta** opisuje firmware MeshCore Tailscale Companion, koji Tailscale VPN ugrađuje u sam node (bez dodatnog računala kod kuće, bez otvaranja portova i bez javne IP adrese). Ima gumbe za otvaranje web flashera i dijeljenje njegovog linka, jer flasher radi na računalu (Chrome ili Edge).

## 1.1.2
- **Nepročitane poruke**: razgovor s nepročitanim porukama otvara se na prvoj nepročitanoj, označenoj crtom s natpisom „Nepročitane poruke”. Prema novijim porukama listaš sam; nova poruka pomiče popis prema dolje samo ako si već na dnu.
- „Proslijedilo repetitora”: broj je crven dok poruku nije proslijedio nijedan repetitor, a zelen od jednog naviše.

## 1.1.1
- **Redoslijed kanala**: drži kanal u kartici Kanali i povuci ga gore ili dolje da promijeniš redoslijed. Držanje bez pomicanja i dalje otvara izbornik kanala, u kojem je sada i **Vrati izvorni redoslijed**.
- Redoslijed se mijenja i sprema **samo u aplikaciji**, posebno za svaki node, i ostaje nakon ponovnog spajanja i ponovnog pokretanja aplikacije. Na node se ništa ne zapisuje: kanali na nodeu ostaju na svojim mjestima, a druge aplikacije spojene na isti node zadržavaju svoj redoslijed.
- **Bluetooth pretraga** prikazuje dva popisa: **U dometu** (nodeovi koje je pretraga pronašla, od najjačeg signala, s crticama signala i dBm, označeni kao *spremljen* ili *novi*) i **Spremljeni – nisu u dometu** (upareni ili spremljeni nodeovi koje pretraga nije pronašla, sivi, ali se i dalje mogu odabrati). Pretraga se pokreće sama kad otvoriš karticu Bluetooth, a spremljeni Bluetooth nodeovi više se ne prikazuju dvaput. Prikazani signal je izglađen (medijan zadnjih očitanja), pa crtice više ne titraju, a i Bluetooth nodeovi upareni samo u Androidu mogu se ukloniti s popisa (uz prečac do postavki Bluetootha za raskidanje uparivanja).
- Spremljeni nodeovi (WiFi, Tailscale, USB i Bluetooth) više nemaju ikonu za brisanje: drži node da ga ukloniš, a aplikacija prije toga traži potvrdu.
- Ispravljeno: brisanje nodea na koji se aplikacija još spajala nije zaustavljalo pokušaje, a „Odustani” odmah nakon pokretanja mogla je poništiti pozadinska usluga ponovnim spajanjem.
- Ispravljeno: „Proslijedilo repetitora” ostajao je na 0 na kanalu koji postoji u više mjesta s istim ključem, npr. drugi „Public” koji se koristi sa scopeom.
- Izraz „čuti” zamijenjen je u cijeloj aplikaciji, npr. „Zadnje detektirani”, „Detektirani kanali koje nemaš”, „Detektiran je kanal …”, „Proslijedilo repetitora: N” i „Tvoj signal kod repetitora” (i na srpskom).

## 1.1.0
- **Mađarski** jezik (Postavke → Izgled → Jezik → Magyar).
- **Čuti #kanali koje nemaš**: aplikacija prepoznaje promet na #kanalima koji nisu dodani (ugrađeni popis čestih kanala, gradova i regija, tvoja imena i kanali spomenuti u porukama) i javlja obavijest jednom po kanalu, s gumbima **Dodaj** i **Ne obavještavaj više**. Isti kanali prikazani su na vrhu kartice Kanali, pa dodaješ samo one koje želiš.
- Postavke → Obavijesti: uključivanje i isključivanje tih obavijesti, vlastita imena kanala za praćenje i reset utišanih kanala.
- Postavke → O aplikaciji: link **Popis promjena** ispod verzije aplikacije otvara promjene te verzije.
- Dodavanje i brisanje kanala sada je trenutno (aplikacija više ne čita ponovno sva mjesta za kanale s nodea).
- Opisi ikona koje čita čitač ekrana sada su na odabranom jeziku.
- Ispravljeno: tip kontakta senzor prikazivao se kao „Sensor” na hrvatskom i srpskom.

## 1.0.9
- Susjedni repetitori: status signala za svaki repetitor – ocjena (odličan / dobar / slab / vrlo slab) uz SNR i RSSI, koliko dobro repetitor čuje tebe, udaljenost te prosječni, najniži i najviši SNR.
- Susjedni repetitori: razvrstavanje po zadnjem čutom, najjačem signalu ili najbližem.
- Susjedni repetitori koji još nisu u kontaktima mogu se dodati jednim dodirom (ili svi odjednom); aplikacija prvo od repetitora dohvati njegov puni naziv.
- Kratki kod (1 bajt) spaja se s repetitorom koji je već prepoznat po duljem kodu; ako i dalje odgovara više repetitora, dodir na upitnik objasni o kojima se radi, najbliži prvi.

## 1.0.8
- Novi ekran **Susjedni repetitori** u izborniku ⋮ (ispod Primljeni adverti): repetitori koje tvoj node čuje izravno, s punim imenima kad su poznata, SNR-om, RSSI-jem, vremenom kad su zadnji put čuti i brojem paketa koji su stigli preko njih. Gumb za osvježavanje pita repetitore u dometu da se jave.

## 1.0.7
- Tipka za slanje adverta: kratki pritisak šalje zero-hop advert, a dugi pritisak flood advert.
- Tailscale → Uređaji u tailnetu: dodirom na uređaj spajaš se na MeshCore node na njemu (prvo traži potvrdu; TCP port se može promijeniti, zadano 5000).

## 1.0.6
- Broj novih primljenih adverta prikazuje se samo uz "Primljeni adverti" u izborniku ⋮, a ne više na ikoni izbornika.

## 1.0.5
- Ispravljene obavijesti: servis za vezu u pozadini sad se uvijek pokreće, pa poruke i obavijesti stižu i nakon izlaska iz aplikacije.
- Razgovor ostavljen otvoren u pozadini sad javlja nove poruke i ostavlja ih nepročitanima dok se ne vratiš.
- Postavke → Obavijesti upozoravaju kad su obavijesti za aplikaciju isključene u Androidu, s prečacem za uključivanje.

## 1.0.4
- Gumb za slanje adverta koristi simbol ((•)), kao u originalnoj aplikaciji.
- Pretraga kontakata otvara se iz gornje trake (ikona povećala) umjesto stalnog polja za pretragu.
- Primljeni adverti premješteni su u izbornik ⋮, s brojačem novih nodeova.

## 1.0.3
- Obavijest o vezi umjesto Bluetooth adrese prikazuje bateriju nodea i, preko Bluetootha, jačinu signala (preko WiFi-ja: LAN ili Tailscale).
- Obavijest o vezi više ne dodaje brojač nepročitanih na ikonu aplikacije.

## 1.0.2
- Polje za pretragu izgleda kao gumbovi kategorija ispod njega (isti rub i zaobljenost, manja visina) i ima gumb za brisanje.

## 1.0.1
- **Otkrij regije u dometu** – pri odabiru scopea regije (zadanog ili za kanal) aplikacija pita repetitore u izravnom dometu koje regije poslužuju, a regiju odabireš jednim dodirom.

## 1.0.0 – prva stabilna verzija
- Ikone kanala kao u originalnoj MeshCore aplikaciji: ((•)) za Public, # za hashtag kanale, lokot za privatne kanale.

## 0.9.9
- Linkovi u porukama su podcrtani i otvaraju se u pregledniku.
- Postavke → Radio → **Veličina hasha putanje** (1, 2 ili 3 bajta po hopu, sprema se na node).
- U radio postavkama dostupno je **svih 48 regionalnih preseta**.
- TX snaga se više ne može postaviti ispod 1 dBm.
- Obavijesti prikazuju samo ikonu MeshCore Go.

## 0.9.8
- Ispravljena provjera ažuriranja.
- Postavke → O aplikaciji → **Licenca**: MIT licenca i korištene komponente otvorenog koda.

## 0.9.6
- **Ažuriranje kroz aplikaciju**: aplikacija jednom dnevno provjerava ima li nova verzija i nudi preuzimanje i instalaciju (može se isključiti).

## 0.9.5
- Kontakti čije ime završava emojijem ili zastavom dobivaju taj emoji kao ikonu.
- Dugi pritisak na kontakt → **Ikona kontakta**: automatski, 1 slovo, 2 slova ili bilo koji emoji.

## 0.9.1 – 0.9.4
- Svaka kategorija kontakata (Svi, Chat, Repetitori, Chat sobe, Senzori, Favoriti) može se sortirati: prvo favoriti, zadnja aktivnost, abeceda ili zadnje čuti. Redoslijed se mijenja dugim pritiskom na kategoriju i pamti se za svaku posebno.
- "Prvo favoriti" prikazuje favorite, a zatim ostale kontakte, abecedno.
- Bolja vidljivost prekidača u AMOLED temi.

## 0.9.0
- **Scope regije**: zadani scope spremljen na nodeu i zaseban scope za svaki kanal (zadani, bez scopea ili odabrana regija).
- **Postavke obavijesti**: privatne poruke, kanali, chat sobe, samo spominjanja, obavijest o prekidu veze, zvuk i vibracija.
- Obavijesti po kanalu: sve poruke, samo spominjanja ili utišano. Kontakti se mogu utišati. Svaka obavijest o poruci ima gumb **Utišaj**.
- Novi jezici: **srpski** i **njemački** (uz hrvatski i engleski).

## 0.8.7
- **AMOLED tema** s pozadinama kao u originalnoj MeshCore aplikaciji.

## 0.8.6
- Naredba `neighbors` na repetitoru prikazuje imena, vrijeme i SNR umjesto kodova ključeva.

## 0.8.5
- Kad je poruka stigla različitim rutama, karta prikazuje **sve rute odjednom u različitim bojama**, s legendom.

## 0.8.3 – 0.8.4
- **Putanja na karti** i za tvoje privatne poruke i tvoje poruke u kanalima.

## 0.8.2
- Uz svaku poslanu privatnu poruku piše kako je otišla: direktno ili floodom i koji je pokušaj.

## 0.8.1
- Dugi pritisak na kontakt: dodaj u favorite / ukloni iz favorita, preimenuj, obriši.

## 0.7.9 – 0.8.0
- Zbijeniji popisi (kontakti, kanali, postavke, primljeni adverti).

## 0.7.4 – 0.7.8
- Ekran **Primljeni adverti** (kao Discover u originalnoj aplikaciji): nodeovi koje je čuo tvoj node, filteri po vrsti, detalji, dodavanje jednim dodirom, uključivanje i isključivanje automatskog dodavanja.
- Kad je uključeno ručno dodavanje, novi adverti se više ne upisuju sami u kontakte.
- Brojač "Čulo repetitora" ispod tvojih poruka u kanalu.

## 0.7.1 – 0.7.3
- Gumb **Nepročitano**: pokazuje koliko razgovora ima nepročitane poruke i vodi ravno u najnoviji.
- Putanja poruke na karti crta se crvenom isprekidanom crtom sa strelicama smjera.
- Ispravke izgleda za Android 15 (nema praznog prostora iznad popisa).

## 0.7.0
- Broj repetitora koji su čuli tvoju poruku u kanalu, s popisom repetitora i njihovim SNR-om.
- Dugi pritisak na poruku: odgovori (@spominjanje), kopiraj, putanja na karti, pošalji ponovno, obriši.
- **Putanja poruke na karti**: repetitori kroz koje je poruka prošla.
- **Kontrola rute za DM**: automatski, uvijek flood ili ručna putanja preko odabranih repetitora.

## 0.6.0
- Opcija **Zapamti lozinku** za prijavu na repetitor i chat sobu (sprema se samo na telefonu).
- Obavijesti koriste ikonu aplikacije.

## 0.5.0
- Službeni simboli MeshCore nodeova na karti, obojeni prema tome koliko je davno node zadnji put čut.

## 0.4.0
- Nova ikona aplikacije.
- **Engleski** jezik (prebacivanje u Postavkama, uz hrvatski).
- Podaci o autoru u Postavke → O aplikaciji.

## 0.3.0
- **Automatski odabir veze**: kod kuće se aplikacija spaja izravno preko WiFi-ja, izvan kuće preko Tailscalea – ništa ne treba ručno prebacivati.
- Jednostavni, okrugli simboli nodeova na karti.

## 0.2.0
- Aplikacija se sad zove **MeshCore Go**.
- Spajanje na nodeove **preko lokalne mreže bez Tailscalea, preko Bluetootha LE i preko USB-a**.
- Zasebni simboli na karti za companion nodeove, repetitore, chat sobe i senzore.
- Podesiva **veličina fonta** i izbor fonta.
- **Stalni rad u pozadini**: zanemaruje štednju baterije, drži vezu s nodeom i **automatski se ponovno spaja** (svaka opcija se može uključiti ili isključiti).

## 0.1.0 – prva verzija
- Android MeshCore klijent s **ugrađenim Tailscaleom**: ne treba zasebna Tailscale aplikacija ni sistemski VPN. Prijava Tailscale auth ključem ili preko preglednika.
- Spajanje na WiFi companion node preko TCP-a, kroz tvoj tailnet.
- Kontakti, kanali i privatne poruke s potvrdom isporuke; chat sobe.
- Administracija repetitora: prijava, status, trace i CLI konzola.
- Karta nodeova.
- Raspored i tijek rada kao u originalnoj MeshCore aplikaciji (Kontakti, Kanali, Karta, Postavke), u vlastitom dizajnu.
