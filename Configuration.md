# Configuration overview

#### The message to display when a player has been kicked.
`kick-message: '&cYou have been kicked.'`

Valid parameters for this option are:
- %check% = gets replaced with the check name they were kicked for.

#### The amount of time to wait before kicking a player, in seconds.
`kick-delay: 0`
#### The message to display when a player has been banned.
`ban-message: '&cYou have been banned for %check%'`

Valid parameters for this option are:
- %check% = gets replaced with the check name they were banned for.

#### The amount of time to wait before banning a player, in seconds.
`ban-delay: 0`
#### The ban type, either by IP or NAME.
`ban-type: NAME`

Valid options are:
- IP
- NAME

#### How long the player should be banned for.
`ban-length-type: DAYS`

Valid options are:
- DAYS
- YEARS
- PERM = permanently.

#### The ban length, ignore this if the `ban-length-type` is `PERM`.
`ban-length: 30`

#### If bans should be broadcasted to all players.
`broadcast-ban: false`

#### The message to broadcast to players if `broadcast-ban` is `true`.
`broadcast-ban-message: '&c%player% was banned for %check%'`

Valid parameters for this option are:
- %player% = gets replaced with the players name.
- %check% = gets replaced with the check name they were banned for.

#### When enabled, Arc will optimize or disable some checks in an attempt to improve TPS.
`tps-helper: true`


#### When the TPS drops below this number, Arc will enable TPS helper if `tps-helper` is `true`.
`tps-lower-limit: 17`

#### The message to display when a player violates a check.
`violation-notify-message: '&8[&cArc&8] &9%player%&f has violated check &c%check%&8(&c%level%&8)&7
  [%information%]'`

Valid parameters for this option are:
- %player% = gets replaced with the players name.
- %check% = gets replaced with the check name they violated.
- %level% = their violation level for that check.
- %information% = extra debug information.
