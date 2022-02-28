Draft [Design game flow #3](https://github.com/SuperIzzo/BattleDyzx/issues/3)

[[/diagrams/game-flow.png|Game Flow]]

# Title Screen

The title screen area (main menu) is simple as we don't have much going on right now.
Obviously it has the option to Play or "Battle" which leads into the match setup and then the game, a few other things that can find home here is information - short instructional on how to play and what the controls are (this information should also be available in the pause menu, but it's not as easily accessible there during an online game).

## Help

At the very least a pop-up explaining the rules and controls. An extension of that idea would be a multi-page tutorial popup with animations. A strategy guide, etc... etc... (I'm leaving the contents of this one for later).

# Match Setup

Match setup consists of two stages - dyzk select and arena select.

## Dyzk Select

This menu supports up to 4 players (at least 1 human and at least 2 players total). The selection of dyzx will be from the available data with an extra option to select a random dyzk. The menu also allows players to add and remove AI. When human players join AIs get automatically removed.

All players get assigned to random initially.

[[/images/dyzk-select-mock.png|Dyzk Select Screen Mock]]

### Examples
<details><summary><i>Super Smash Bros</i></summary>
[[https://static.wikia.nocookie.net/ssb/images/8/8a/Character_select_screen.png|Smash Character Select|width=600px]]
</details>
<details><summary><i>Marvel Ultimate Alliance 3</i></summary>
[[https://cdn.mos.cms.futurecdn.net/JU6Qppc2DntnhGjeuzEv7K.jpg|Marvel Ultimate Alliance 3 Character Select|width=600px]]
</details>

## Arena Select

This menu allows selecting an arena from the list of available ones, it is only necessary for one player to choose in doing so the game automatically resumes to battle. Default option is "random".

[[/images/arena-select-mock.png|Arena Select Screen Mock]]

### Examples
<details><summary><i>Marvel vs Capcom Infinite</i></summary>
[[https://presstartoplay.com/wp-content/uploads/2017/11/MvCI-stage-select.jpg|Marvel Vs Capcom Infinite Stage Select|width=600px]]
</details>

<details><summary><i>Street Fighter V</i></summary>
[[https://assets.vg247.com/current//2018/01/street_fighter_5_arcade_edition_stages.jpg|Street Fighter V Stage Select|width=600px]]
</details>

<details><summary><i>Tekken 7</i></summary>
[[https://geekout.ph/images/PixelKings/tekken_7_season_2_stage_select_screen.jpg|Tekken 7 Stage Select|width=600px]]
</details>

# Battle

## HUD

[[/images/hud-mock.png|HUD Mock]]

The 3 pieces of HUD we need for free-to-all are the meter widget, player arrow only and control direction arrow.
The RPM meter widget shows:
* The player's dyzk (non-spinning?)
* Player Id (P1/P2/CPU/etc...)
* The current RPM
* Recent damage to the RPM (in the form of particles, flashing and/or bar damage segment)

### RPM Bar 

The RPM bar is basically an HP bar that shows remaining RPM.

[[/images/rpm-bar.png|RPM Bar|width=500px]]

The recent damage indicates collision damage from the most recent attacks. The recent damage resets after 3 seconds of no damage. Note that RPM gradually decreases over time - that does not reset the counter, also recent damage is anchored to the RPM before damage started (so right side of the dark red portion of the bar does not move).

The RPM bar can also be styled as a ring which fits the theme better also allows for one more piece of information - the direction of the spin (CW or CCW) can match the direction of the bar.

[[/images/rpm-bar-circular.png|RPM Circular Bar|width=300px]]

The player arrow indicate which player controls which dyzk on the screen (or in very specific cases off screen).

Notes: the 4 bars being in 4 corners was a terrible idea, information is too scattered and difficult to scan. Keeping the symmetry made it harder to read. I'll put it on the top of the screen all facing the same way (with regards to spin). 

### Player Arrow

The player arrow has 2 functions (there's 2 of them actually).
1. Indicate which player is which (color + label)
2. Indicate which direction the player is pushing control towards

[[/images/player-arrows.png|Player Arrows|width=300px]]

When the player is not controlling the dyzk the arrow is a triangle pointing down with the label above the player's dyzk. When the dyzk is being controlled the arrow rotates in the direction of the input and also changes size according to the strength of the input (when using gamepad stick).

### Examples

<details><summary><i>Super Smash Bros</i></summary>
[[https://www.smashbros.com/wii/en_us/gamemode/various/images/various15/various15_071127b-l.jpg|Super Smash Bros HUD|width=600px]]
</details>

<details><summary><i>Beyblade VForce (for Gamecube)</i></summary>
[[https://s.uvlist.net/l/y2011/03/82086.jpg|Beyblade VForce (for Gamecube)|width=600px]]
</details>

## Pause Menu

Pause menu should pause the game in single player. It is needed in M1 so players can cancel a match and not have to wait for it to complete. The pause menu can optionally contain the help menu so player can refresh on mechanics or look up relevant information (such as controls).

## Victory

### Determining the winner
There may be multiple modes in the future, but for one we have - free for all elimination. Players have 1 life, they are eliminated when either their RPM reaches 0 or get knocked out of the arena. The game ends when only one dyzk remains spinning in the arena. If all human players are eliminated and only CPU are left in the ring we allow players to skip to the results (holding start) in which case we use a heuristic to determine the ranking of CPU (e.g. RPM left).

### Victory Screen
The victory screens comes at the end once a winner has been determined or all human players have been eliminated*. The victory screen shows the ranking of each player along with various stats such as amount of damage dealt, highest combo, etc...

[[/images/victory-screen.png|HUD Mock]]

### Examples
<details><summary><i>Super Smash Bros</i></summary>
[[https://user-images.githubusercontent.com/2572547/153719080-f6a1b180-7876-4813-9e74-b7e65fd49c15.png|Super Smash Bros Victory Screen|width=600px]]
</details>

