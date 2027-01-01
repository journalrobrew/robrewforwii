# RoBrew for Wii

RoBrew on the Nintendo Wii: build your own places, script them in Lua and play them online together with players on the 3DS. Same server, same account, same games.

Current version: **5.7** (build 5721) - the same build as the [3DS version](https://github.com/journalrobrew/robrewupdate). The Wii version is a **beta**.

## Download

**[RoBrew_Wii_SD.zip](https://github.com/journalrobrew/robrewforwii/raw/main/RoBrew_Wii_SD.zip)**

1. Unpack the zip on the root of your SD card. You get `apps/robrew` and `goblocks3d`.
2. Put the SD card in the Wii and start **RoBrew** from the Homebrew Channel.

You need a Wii (or a Wii U in Wii mode) with the Homebrew Channel. It plays with a Wii Remote + Nunchuk, a Classic Controller or a GameCube controller.

## Updating

In the app: **Settings > Updates > Update now**. Only the files that changed are downloaded. Your account, places and items stay.

Does that not work? Unpack the newest zip over the old files on your SD card.

## What is new

### 5.7

- Build 5721: You can publish four games now instead of two.
- Build 5720: Mix bodies: torso, arms and legs from different bodies (Avatar > Body). Clothes follow the Woman, Man and Neutral bodies instead of lying around them like a box. Jumps are equally high at every frame rate. You no longer slide off the side of a truss: pull back to climb down, A to jump off. The Pinstripe Fedora has its stripes. Icons for the PS Vita, DSi and PSP next to names.
- Build 5716: The RoBrew and Community labels are gone from the pictures of games: who made a game stands under its name.
- Build 5715: Donation Plaza has its own map now: a round road with 22 wooden stands, lamps, benches, cliffs and a shop where you can buy clothes.
- Build 5714: New Home and Discover, badges on the game page, Donation Plaza with a new map, new stands and your own donation buttons, a new Daily Brew map, Trail Ranger and Ironwood clothes, server size up to 10 for your own games, and a more reliable animation editor in RoBrew Studio.
- Build 5713: Every page is made for the TV now: Groups, a group, members, Manage, Trades, Find players, Feed, all games, servers, new world, world settings, Avatar, Shop and buying. A More panel, a bar with the buttons, your BrewBux and the time. B is always Back, the D-Pad reaches everything, and a press lands exactly where you point. Messages and notices show up in the menus.
- Build 5712: New look for profiles, Create, About, Trades, Groups and the Feed on your TV, the tabs of Avatar and Shop fit now, and Donation Plaza is easier to read.
- Build 5711: New game: Donation Plaza - claim a stand, write on it and give each other BrewBux, with coins, light and your avatars. Moderators: the RoBrew account can make players moderator.
- Build 5710: **a new look for the whole TV**: the picture of the game you are on fills Home, with its name, Play and Details over it and the rows of games under it; the page of a game, Friends and Settings are see-through too, and everything is drawn a bit bigger.
- Build 5709: the menu in a game has a new look: see-through over the running game, calmer, with fewer boxes and colours.
- Build 5708: the menu in a game: the tabs at the top, the players under them over the whole width, and Leave, Reset and Resume in a row at the bottom.
- Build 5707: **made for a TV**: a new menu in games (Resume, Reset and Leave at the left; People, Settings, Report, Help and Invite as tabs), and Friends, a friend, Settings, Updates and the page of a game now fill the whole TV. Everything works with the pointer and with the D-Pad.
- Build 5706: the same build as on the 3DS (a fix in the 3DS menu).
- Build 5705: **scripts can hide any player**: everybody in the game has a Character now, `Transparency` works on every part of every player (head, torso, arms, legs), and `RoBrew.HidePlayer(player)` hides a whole player at once. A player who hides in a script is hidden for the others too.
- Build 5704: **the Christmas Event is always there**: on Home, right under your friends, and first on Discover, also when you are offline or the server does not say so. Open until 30 December, 23:59 (Dutch time).
- Build 5703: **the Christmas Event is easy to find again**: Discover on the 3DS opens on it (it was just out of sight above the first row). Open until 30 December, 23:59 (Dutch time).
- Build 5702: **things to do in the 3DS Community**
  - Every few minutes something happens for everybody at once: the **Color Floor** on the stage (stand on the right color, ten rounds), a **Coin Rain** on the square and a hidden **Treasure**.
  - **Fishing** at the sea and the pond, with a book of 12 fish. The **Village Run**: through the rings and up the lighthouse, against the clock.
  - Ten **golden shells** to find and three **tasks** on the board every day. Villagers to talk to, and the football is the same ball for everybody now.
- Build 5701:
  - **Forgot your password?** Set a secret question (your pet's name, your favorite food ...) in Settings. On the log-in page "Forgot Password" asks it and lets you pick a new password.
  - No more being logged out by itself: when the server cannot be reached at the start RoBrew keeps trying, and every console keeps its own log-in (logging in on the Wii signed the 3DS out).
  - Games with very many Parts: Parts that a script clones or makes are drawn again (they stayed invisible).
  - Shadows no longer hang in the sky in some games.
  - The Pinstripe Fedora is no longer back to front.
- Build 5700:
  - **A new 3DS Community**: a village by the sea, with a square and fountain, a stage, a cafe, a beach and a pier, a lighthouse you can climb, a windmill, a football field, a playground and a tree house.
  - A crash when you get hurt (the rumble) is fixed.
  - Play and Join always start the game you picked.
  - Players with this version get a server with the new Zombie Attack maps (Dead Town, Old Farm, The Docks, Graveyard).
  - From now on the 3DS and the Wii version get their updates at the same time.

The folder `apps/robrew` holds the same files as the zip, one by one: the update inside the app uses them.
