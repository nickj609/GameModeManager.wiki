## Server Commands

| Command                     | Description                                                                                                |
| :-------------------------- | :--------------------------------------------------------------------------------------------------------- |
| `css_gamemode <mode>`       | Sets the current mode.                                                                                     |
| `css_warmupmode <mode>`     | Schedules and sets the game mode to be used during the warmup period.                                     |
| `css_endwarmup`             | Ends the custom warmup mode, transitioning to the scheduled or default game mode.                         |
| `css_startwarmup <mode>`    | Immediately starts a custom warmup mode with the specified mode.                                           |
| `css_timelimit <true\|false> optional: <seconds>` | Enables or disables a time limit for the map. Optionally, you can specify the time limit in seconds. |
| `css_rtv_extend <true\|false>` | Enables or disables extending the current map.                                                            |
| `css_rtv_enabled <true\|false>` | Enables or disables the Rock the Vote (RTV) system.                                                       |
| `css_rtv_duration <seconds>` | Sets the duration of an RTV vote in seconds.                                                               |
| `css_rtv_max_extends <extends>` | Sets the maximum number of times a map can be extended via RTV.                                       |
| `css_rtv_end_of_map_vote <true\|false>` | Enables or disables a vote to change the map at the end of the current map.                       |
| `css_rtv_rounds_before_end <rounds>` | Sets the number of rounds remaining before an end-of-map vote can be initiated.                     |
| `css_rtv_seconds_before_end <seconds>` | Sets the number of seconds remaining before an end-of-map vote can be initiated.                   |
| `css_rtv_start_vote <duration> <true\|false>` | Starts an RTV vote with a specified duration. The boolean determines if the map or mode changes immediately upon vote completion. |
	
## Admin Commands

| Command                                     | Description                                                                                                                                                                                                                          |
| :------------------------------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `!timelimit <true\|false> optional: <seconds>` | Sets the time limit for the current map.                                                                                                                                                                                           |
| `!maps`                                    | Displays an admin menu for changing the map. Depending on map mode, it shows maps for the current game mode or all modes.                                                                                                        |
| `!map <map name> <workshop id>`            | Changes the map to the map specified. The workshop ID is *optional* and only required for maps that aren't explicitly set for a given map group.                                                                                   |
| `!modes`                                   | Displays an admin menu for changing the game mode.                                                                                                                                                                                 |
| `!mode <mode name>`                        | Changes the game mode to the mode specified. For example, for **mg_surf** you would do **!mode surf**.                                                                                                                             |
| `!settings`                                | Displays an admin menu for enabling or disabling custom game settings.                                                                                                                                                           |
| `!setting <enable\|disable> <setting name>` | Enables or disables a custom game setting. For example, for **enable_movement_unlock.cfg** you would do **!setting movement_unlock**.                                                                                             |

## Player Commands

| Command         | Description                                                                                                                                                                                                                                |
| :-------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `!rtv`         | Rocks the vote!                                                                                                                                                                                                                          |
| `!nominate <map\|mode>` | Nominates a map or game mode for the RTV vote.                                                                                                                                                                                          |
| `!game`        | Displays a **dynamic** menu of all player commands.                                                                                                                                                                                          |
| `!nextmap`     | Displays the next map.                                                                                                                                                                                                                     |
| `!nextmode`    | Displays the next mode.                                                                                                                                                                                                                    |
| `!currentmap`  | Displays the current map.                                                                                                                                                                                                                  |
| `!changemap`   | Displays a **dynamic** menu of all per-map votes that can be created. Depending on map mode, it shows maps for the current game mode or all modes.                                                                                         |
| `!timeleft`    | Displays the time left in the current map.                                                                                                                                                                                                 |
| `!currentmode` | Displays the current game mode.                                                                                                                                                                                                            |
| `!changemode`  | Displays a menu of all per-mode votes that can be created.                                                                                                                                                                                 |
| `!changesetting` | Displays a menu of all per-setting votes that can be created.                                                                                                                                                                              |
