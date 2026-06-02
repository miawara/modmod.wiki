## Aliases
 - /mv (/mod vanish)
 - /tcmv (/track clear && /mod vanish)


## Player Tracking
Use `/track <player_name>` to add a player to the tracker list, and use `/track clear` to clear the tracker list.
Clicking on reports also automatically adds them to the tracker, sends you to their server and teleports you to them as well as alt checking their account.
<br><br>
Tracked players are drawn with an outline on your HUD, as well as a hit range indicator that shows their entity interaction range and turns green if any player is within their range. <br>(Note: this should be used only as a guide to determining if someone is reaching because it doesn't take into account ping or lag, and certain timings for attacking will appear to be outside of the players range even though its legitimate)
<br><br>

<img style="height: auto;" alt="Player tracker outlining a player" src="https://github.com/user-attachments/assets/6433f1db-f0d6-4ab1-9f3b-87374f552951" />
<br>

## Node Switcher Screen
Default keybind is `[K]`
<br><br>
<img style="height: auto;" alt="Node switcher screen" src="https://github.com/user-attachments/assets/11f8a2c9-4937-446b-a0ae-225ee7a3f85c" />

<br>
<br>

## Punish Shortcut Screen
The default keybind for opening the moderator shortcut screen is `[X]`, and opens a menu that lets you execute non-case-specific punishments (ie: stuff like inappropriate plot content that requires the duration to be determined on a case-by-case basis) with the punishment duration being automatically determined based on the player's punishment history. Press `[Shift]` to execute commands silently.
<br>
<br>
Player history is determined by matching certain keywords and regex patterns with a player's /history, which may not always be accurate as punishment reasons are not always consistent. Punishment entries that contain special formatting or characters like newline characters, or punishments given to yourself are discarded.
<br>
<br>
**NOTE:** The following punishments are not counted for punishment severity after `30 days`:
 -  Spamming \[SPAMMING]
 -  Plot Ad Misuse \[PLOT_AD]
 -  Filter Bypass \[FILTER_BYPASS]
<br>
<img style="height: auto;"alt="mod screen showcase" src="https://github.com/user-attachments/assets/8b030f65-bcee-4d01-a322-43ad3ec65180" />


## Report Screen
The default keybind for opening the moderator shortcut screen is `[O]`, and opens a menu that shows all recent reports while you have been connected to the server. Clicking on the report automatically runs the following commands and adds them to the player tracker:
 - /alts \<name>
 - /history \<name> 9999
 - /server \<node>
 - /tp \<name>


Additionally clicking on a report sets its status to `HANDLED`. If you have `report_msg_hash` enabled, clicking on a report will send `handling report ID=$REPORT_HASH` in moderator chat. If you recieve this message in modchat the report matching that hash will be set to handled. 
<br>
<br>
<img style="height: auto;" alt="report screen" src="https://github.com/user-attachments/assets/9391880e-b728-46a0-aa76-acf2242e5c65" />


