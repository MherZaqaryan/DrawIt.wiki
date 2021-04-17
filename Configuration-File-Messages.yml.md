### Version: 1.0
***
```YAML
#This is the prefix, you can use this in messages by using '{prefix}'
prefix: '&8▍ &b&lDraw&a&lIt &8▏&r'

#This message will display when normal player ran /DrawIt
player-commands:
  - '&b&lDraw&a&lIt &c&lCommands'
  - '&7/DrawIt Join (Game) &8- Join the specified game.'
  - '&7/DrawIt Quickjoin &8- Quick join game.'
  - '&7/DrawIt Skip &8- Skip word when drawer.'
  - '&7/DrawIt Leave &8-Leave from current game.'
  
#This is some other messages
player-join: '{prefix} &7{player} &ajoined the game.'
player-quit: '{prefix} &7{player} &cquit the game.'
full-game: '{prefix} &c&lThis game is full.'
in-game: '{prefix} &c&lYou can''t do this while in game.'
not-in-game: '{prefix} &c&lYou are not in game.'
not-spectating: '{prefix} &cYou are not spectating game.'
game-not-found: '{prefix} &cThat game not found.'
game-not-enabled: '{prefix} &cThis game not enabled.'
next-round: '{prefix} &9{drawer} &7is now drawing! &8[Round {round}].'
quit-mid-game: '{prefix} &b&lThe Drawer &c&lquit mid-drawing. Round ended.'
word-announce: '{prefix} &7&lThe word was: &3&l{word}.'
everyone-got-word: '{prefix} &c&lRound over! &a&lEveryone got the word.'
player-guessed: '{prefix} &e&l{guesser} &a&lguessed the word for &3&l{points} points.'
drawer-chat-lock: '{prefix} &c&lYou cannot chat while you are drawer.'
no-permission: '{prefix} &cCommand dose not exists or you don''t have permission.'
not-drawer-to-skip: '{prefix} &cYou need to be drawer to skip.'
skip-no-permission: '{prefix} &cYou cant skip the game, you need to be at least VIP.'
game-skipped: '{prefix} &c&l{drawer} decided to skip.'
quick-join-game-not-found: '{prefix} &cCurrently there is no game available to join.'

meaning-no-body: Nobody
color-picker-title: '&5&lColor Picker'

#This is action bar messages
action-bar-messages:
  start-countdown: '&aStarting game in &a&l{time}.'
  start-countdown-under-5: '&aStarting game in &c&l{time}.'
  drawer: '&e&lYou must draw: &f&l{word}&e&l!'
  pick-word: '&e&lWaiting for the drawer to pick a word.'
  start-draw: '&e&lWaiting for the drawer to start drawing.'
  guessers: '&e&l{word}'
  hiding-character: _

#This stuffs are about scoreboard
scoreboard:
  waiting: '&8Waiting...'
  no-drawer: '&8None'
  leader-format: '&f{point} &8- &7{player}'

#This is game end message
game-end-message:
  - ''
  - '       &c&lGame Over! &9{winner_1} &7won the game!'
  - ''
  - '            &2Place 1 &8- &9{winner_1}'
  - '            &ePlace 2 &8- &9{winner_2}'
  - '            &6Place 3 &8- &9{winner_3}'
  - ''
  - ''
  - '&cGame will restart in 10 seconds.'

#This is lobby items
lobby-items:
  game-selector:
    display-name: '&aGame Selector &7[Right-click]'
    lore:
      - ''
      - '&7Click to open game selector'
  return-to-lobby:
    display-name: '&cReturn to lobby &7[Right-click]'
    lore:
      - ''
      - '&7Click to return to lobby.'

#This is waiting items
waiting-items:
  leave:
    display-name: '&cLeave &7[Right-click]'
    lore:
      - ''
      - '&b► Click to leave.'

#This is spectate items
spectate-items:
  teleporter:
    display-name: '&aTeleporter &7[Right-click]'
    lore:
      - ''
      - '&b► Click to open teleporter menu.'
  leave:
    display-name: '&cLeave &7[Right-click]'
    lore:
      - ''
      - '&b► Click to leave.'

#This is games menu
games-menu:
  settings:
    title: '&7Game Selector'
    waiting:
      display-name: '&a{game}'
      lore:
        - ''
        - '&7Players: &f{in}/{max}'
        - '&7State: &f{state}'
        - ''
        - '&b► Click to join'
    starting:
      display-name: '&a{game}'
      lore:
        - ''
        - '&7Players: &f{in}/{max}'
        - '&7State: &f{state}'
        - ''
        - '&b► Click to join'
    playing:
      display-name: '&a{game}'
      lore:
        - ''
        - '&7Players: &f{in}/{max}'
        - '&7State: &f{state}'
        - ''
        - '&b► Click to spectate'
    waiting-slots:
      display-name: '&7Waiting...'
      lore:
        - ''
        - '&bWaiting for instance...'

  items:
    spectate-game:
      display-name: '&c&lSpectate Game'
      lore:
        - ''
        - '&7Allows you to browse'
        - '&7playing games to spectate'
        - ''
        - '&b► Click to view games'
    quick-join:
      display-name: '&a&lQuick Join'
      lore:
        - ''
        - '&7Adds you to join the'
        - '&7quick join queue to find'
        - '&7you a game!'
        - ''
        - '&b► Click to join queue'


#This is select word menu
select-word-menu:
  settings:
    title: '&8Select a Word'
  word-item:
    display-name: '&e&l{word}'
    lore:
      - ''
      - '&7Click to select: &f{word}'
      - '&7as the word!'
      - ''
      - '&b► Click to select'

#This is spectate menu 
spectate-menu:
  settings:
    title: '&7Spectate Game'
    game:
      display-name: '&e{game}'
      lore:
        - ''
        - '&7Players: &f{in}/{max}'
        - '&7State: &f{state}'
        - ''
        - '&b► Click to join'
  items:
    back:
      display-name: '&c&lBack'
      lore:
        - ''
        - '&b► Click here to go back'

#This is teleporter menu
teleporter:
  settings:
    title: '&7Teleporter'
  player-head:
    display-name: '&9{player}'
    lore:
      - ''
      - '&bClick to teleport.'

#This is drawer tools item with display name and lore.
drawer-tools:
  thin-brush:
    display-name: '&6&lThin Brush'
    lore:
      - ''
      - '&7Paints a one pixel line.'
  thick-brush:
    display-name: '&e&lThick Brush'
    lore:
      - ''
      - '&7Paints a three pixel dot.'
  spray-canvas:
    display-name: '&b&lSpray Canvas'
    lore:
      - ''
      - '&7Splatters the canvas.'
  fill-can:
    display-name: '&d&lFill Can'
    lore:
      - ''
      - '&7Fills are with selected color.'
  burn-canvas:
    display-name: '&c&lBurn Canvas'
    lore:
      - ''
      - '&7Clears the canvas.'

#Scoreboards
scoreboards:
  #This is lobby scoreboard
  lobby:
    title: '&b&lDraw&a&lIt'
    lines:
      - ''
      - '&a&lPlayer'
      - '&7{player}'
      - ''
      - '&e&lYour Stats'
      - '&3Points: &b{points}'
      - '&3Games Played: &b{games_played}'
      - '&3Victories: &b{victories}'
      - '&3Correct Guesses: &b{correct_guesses}'
      - '&3Incorrect Guesses: &b{incorrect_guesses}'
      - '&3Skips: &b{skips}'
      - ''
      - '&8&m--------'
      - '&emc.server.net'
  #This is game scoreboard
  game:
    title: '&b&lDraw&a&lIt'
    lines:
      - ''
      - '&e&lRound Time'
      - '{time}'
      - ''
      - '&b&lRound Info'
      - '&7Rounds Left: {rounds_left}'
      - '&7Drawer: {drawer}'
      - ''
      - '&c&lLeaders'
      - '{leader_1}'
      - '{leader_2}'
      - '{leader_3}'
      - ''
      - '&8&m--------'
      - '&emc.server.net'

#This is chat format
chat-format:
  #When player is in lobby
  lobby: '&e{points} &8▍ {pointFormat} &7{player} &8» &7{message}'
  #When player is in game which is waiting
  waiting: '&e{points} &8▍ {pointFormat} &7{player} &8» &7{message}'
  #When player is in game
  game: '{pointFormat} &7{player} &8» &7{message}'
  #When player is spectator
  spectator: '&e{points} &8▍ &4SPEC &8▏ {pointFormat} &7{player} &8» &7{message}'
```