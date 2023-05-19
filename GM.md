# GM Commands & API
## Commands
1. `level <number>`.
    * Set the player level.
    * Examples:
        - `level 88`
2. `avatar <add|exp|modify> <avatarId> <...>`.
    * Add avatar to user account or modify avatar stats.
    * Examples:
        - `avatar add 713`
        - `avatar modify 713 level 80`
3. `give <avatars|weapons|stigmata|materials>`.
    * Give all avatars or weapons or stigmata or materials in the game to the max.
    * Examples:
        - `give avatars`
## API
### Routes
* `/gm/sessions` <GET>
    * List currently active session
* `/gm/execute` <POST>
    * Execute commands
    * Payload
        * cmd - required <string>
        * session_id - optional <string>
        * uid - optional <string>