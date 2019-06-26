# Changelog

#### 1.0.5

##### Fixed bugs (CLI)

- Reloading new rooms with `autoStart: true` threw error.
- Loading a plugin from invalid path threw a cryptic error.
- Reloading room config that added `plugins` option threw error.
- The command `rooms` did not work if ran on closed room.

#### 1.0.4

##### Fixed bugs (CLI):

- Reloading config did not restart all running rooms because of
  missing await statement.

#### 1.0.3

##### Fixed bugs (CLI)

- Included `host` role in the example configs.

#### 1.0.2

##### Fixed bugs (CLI)

- Loading config with syntax error now displays the correct error.
- Removed host player when listing players.

##### New features (CLI)

- Show error stack if command throws one.
- Indicator for admin player is more clear when listing players.
- Display a link where to get the token when opening rooms.

#### 1.0.1

##### Fixed bugs (API)

- Wrong event name when closing room.

## 1.0.0

Moved out of beta version