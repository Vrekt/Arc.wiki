#### If the check is enabled.
`enabled: true`

#### If the check should cancel.
'Cancel' means either teleporting back, cancel an event, packet or action.

`cancel: true`

#### The level at which to start cancelling.
If the players violation level is above this number the check will cancel.

`cancel-level: 0`

#### If this check should notify player violations
If a player fails the check players with the appropriate permissions will be notified. 

`notify: true`

#### When to start notifying.
- `1` indicates on every violation. 
- `2` would indicate every violation that can be divided by 2,
For example 2, 4, 6, 8, 10, etc.

- `4` would indicate every violation level that can be divided by 4,
For example: 4, 8, 12, 16, 20, etc.

- etc.

`notify-every: 1`

#### If the check should ban players.

`ban: true`

#### The violation level at which to ban players.
If their violation level is greater than this number the player will be banned.

`ban-level: 50`

#### If this check should kick players.

`kick: true`

#### The level at which to kick players.
If their violation level is greater than this number the player will be kicked.

`kick-level: 20`