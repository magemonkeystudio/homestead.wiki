## Player Commands
These commands are specifically designated for players
## House Commands

| Command                  | Description                                                                                           |
|--------------------------|-------------------------------------------------------------------------------------------------------|
| `/house add <player>`     | Allows players to share their plot with friends. Adds the player to the plot's WorldGuard region.      |
| `/house remove <player>`  | Removes a player from the owner's plot region.                                                        |
| `/house players`          | Lists the members of the plot region.                                                                 |
| `/house sell <player> <price>` | Sends a plot sale offer to a player. The player must use `/house buy <player>` to accept the offer.|
| `/house buy <player>`     | Accepts a sell offer from another player selling their plot region.                                   |
| `/house list`             | Displays a list of plot regions the player owns.                                                      |
| `/house home`             | Teleports the owner and members of the plot region to the plot's home location.                       |
## Admin Commands
These commands can be sent by the player or by the console.
## Homestead Commands

| Command                                      | Description                                                                                      |
|----------------------------------------------|--------------------------------------------------------------------------------------------------|
| `/homestead reload`                          | Reloads the plugin.                                                                              |
| `/homestead saveall`                         | Saves region data to the file.                                                                   |
| `/house admin owner <id> <owner>`            | Sets the owner of the plot.                                                                      |
| `/house admin addplayer <id> <player>`       | Adds a player to a plot.                                                                         |
| `/house admin removeplayer <id> <player>`    | Removes a player from the plot.                                                                  |
| `/house admin sign <id>`                     | Sets a sign to the plot region for renting interaction.                                           |
| `/house admin sethome <id>`                  | Sets the home location of a plot (recommended to use within the plot region).                     |
| `/house admin create <id> <deed>`            | Creates a new plot region and assigns the required deed type for renting.                         |
| `/house admin update <id>`                   | Updates a plot's sign.                                                                           |
| `/house admin expiry <id> <seconds>`         | Changes the plot's expiration time in seconds (useful for testing).                              |
| `/house admin admin <id> <deed>`             | Sets the required deed type for renting the plot region.                                          |
| `/house admin remove <id>`                   | Removes a plot region from the server (cannot be undone).                                         |
