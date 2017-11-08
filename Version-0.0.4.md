This is the first beta release of Quaternion, long-overdue, with 250+ commits and more than a year since 0.0.1. Under the hood, libqmatrixclient has also evolved to beta; all features of its [version 0.1](https://github.com/QMatrixClient/libqmatrixclient/releases/tag/v0.1) listed in its release notes are exposed in Quaternion.

## Thanks
This release is a collective effort of: Kitsune Ral (@KitsuneRal), Malte Brandy (@maralorn), Elvis Angelaccio (@elvisangelaccio), Felix Rohrbach (@Fxrh), and [others](https://github.com/QMatrixClient/Quaternion/graphs/contributors?from=2016-09-12&to=2017-11-06&type=c). Many thanks to everybody, as well as our lovely users/testers!

## Changes
The [commit log](https://github.com/QMatrixClient/Quaternion/commits/v0.0.4) lists all the changes, here are the highlights:
- Feature: Multiple Matrix accounts support (double login under the same user works too; you'll have two access tokens and can go wild with your alter-ego)
- Feature: Tab autocompletion for member names (special thanks to @maralorn)
- Feature: Room invites can be seen and accepted in Quaternion
- Feature: Room forgetting
- Feature: An array of new slash-commands in addition to /me, /join and /leave: /invite, /kick, /ban, /unban, /notice, /topic, /shrug, /forget, /nick
- Feature: Read marker with user activity detection; read receipts for the local user are sent and received/processed, providing seamless experience when moving across clients
- Feature: Room avatars - in the room list and in the header above the timeline
- Feature: Rooms can be marked as read from the room context menu
- Feature: A quick-scrolldown button to get you back to the latest messages after scrolling infinitely to olden times
- Feature: Entered but not sent messages are saved on a per-room basis; previously sent messages are accessible with up-down cursor keys
- Feature: Smooth infinite scrolling; as few "bumps into the ceiling" as possible
- Feature: Tooltips in user list; better tooltips in rooms list
- Feature: Splash screen (to entertain a user with a nice logo while Quaternion loads things)
- Enhancement: System palette is respected across the whole application; dark themes are fully supported
- Enhancement: Rooms in all states (include Invite and recent Leave) are shown; the state is visualised both in icons and in room names text
- Enhancement: Faster Quaternion startup thanks to room state caching
- Enhancement: URLs even in plain text messages are clickable (URLs that are not links in HTML messages are left untouched)
- Enhancement: Device name can be specified upon login (making Quaternion instances more recognisable in Riot's user device list)
- Enhancement: Room list and user list can be shown/hidden from the menu; the number of rooms/users is shown in the captions
- Enhancement: a Windows binary is packaged along with Qt and runtime libraries, to save poor Windows folks from having to setup a build environment (which is especially cumbersome on that platform)
- Enhancement: to balance on Linux users, Flatpak support is directly in the source tree
- Enhancement: for MacOS users, just checking in CI that things still compile on your platform, nothing else so far
- Enhancement: A nicer-looking and less wild slider for infinite scrolling (though people still mistake it for a usual scrollbar and complain...)
- Enhancement: Room state changes (topic, aliases changes etc.) are listed in the timeline
- Enhancement: Attempt to join an invalid room will bring you a message instead of silently failing
- Enhancement: hover on a link in the timeline to see the actual target in the status bar
- Fix: Quaternion did not respect server-side ordering of messages
- Fix: Member state changes (e.g. renames) looked like joins; now they are displayed like respective changes
- Lots of stabilization work and bugfixes: less memory leaks, smaller memory footprint in general, less crashes
- Some work on documentation (README.md, that is); user manual is very much away from radars still

## QMatrixClient GitHub organisation
As we grew, separate personal GitHub repos became unscalable, so a GitHub organization has been made to host Quaternion and libqmatrixclient, a single meeting place for everybody involved: [QMatrixClient](https://github.com/QMatrixClient) (coincidentally, it's also the original name of Quaternion).