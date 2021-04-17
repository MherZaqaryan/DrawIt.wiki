### Version: 1.0
***
```YAML
# When a player is not in-game and ran /DrawIt Leave it will connect to the lobby server.
lobby-server: lobby


#This is a MySQL if you want to collect data enable it (Default: SQLite)
mysql:
  enabled: false
  host: localhost
  port: '3306'
  database: drawit
  username: root
  password: pass


#Enable to see the formatted chat
use-chat-format: true


#Countdowns
countdowns:
  #With seconds
  starting: 20
  word-choose: 10
  per-round: 70
  after-round: 3
  restart: 10

#Sounds
sounds:
  #Sound,Volume,Pitch
  starting-under-5: CLICK,1,1
  word-choose: SUCCESSFUL_HIT,1,0
  spray-canvas: DIG_GRASS,0.5,0.5
  color-pick: SUCCESSFUL_HIT,1,1
  letter-explain: CHICKEN_EGG_POP,1,2
  less-time: BLOCK_NOTE_BASS,1,1
  word-guess: ANVIL_LAND,1,1
  game-over: WITHER_DEATH,1,1


#These items will set into a player hand when he is in the lobby
lobby-items:
  game-selector:
    material: CHEST
    enchanted: false
    slot: 0
    command: drawit menu games
  return-to-lobby:
    material: SLIME_BALL
    enchanted: false
    slot: 8
    command: drawit leave

#These items will set into a player hand when he is in-game and the game is waiting or starting
waiting-items:
  leave:
    material: SLIME_BALL
    enchanted: false
    slot: 8
    command: drawit leave

#These items will set into a player's hand when he is spectating game
spectate-items:
  teleporter:
    material: COMPASS
    enchanted: false
    slot: 0
    command: di menu teleporter
  leave:
    material: ARROW
    enchanted: false
    slot: 8
    command: di leave


#This is drawer tools, you may change material, slot or make it enchanted (You cant add new items here)
drawer-tools:
  thin-brush:
    material: WOOD_SWORD
    enchanted: false
    slot: 0
  thick-brush:
    material: DIAMOND_SWORD
    enchanted: false
    slot: 1
  spray-canvas:
    material: SHEARS
    enchanted: false
    slot: 2
  fill-can:
    material: BUCKET
    enchanted: false
    slot: 3
  burn-canvas:
    material: BLAZE_POWDER
    enchanted: false
    slot: 8

#This is games menu
games-menu:
  settings:
    #This is menu size
    size: 45
    #This is the slots that will be use to set the games
    slots:
      - 28
      - 29
      - 30
      - 31
      - 32
      - 33
      - 34
    #Enable this to show playing games too
    show-playings: false
    #This item is when game on waiting state
    waiting:
      material: STAINED_CLAY:5
      enchanted: false
    #This item is when game on starting state
    starting:
      material: STAINED_CLAY:4
      enchanted: false
    #This item is when game on playing state
    playing:
      material: STAINED_CLAY:14
      enchanted: false
    #This item is for empty slots
    waiting-slots:
      material: STAINED_GLASS_PANE:7
      enchanted: false
  #This is configurable like lobby, waiting or spectate items
  items:
    spectate-game:
      material: MAGMA_CREAM
      enchanted: false
      slot: 12
      command: drawit menu spectate
    quick-join:
      material: MINECART
      enchanted: false
      slot: 14
      command: drawit quickjoin

#This is select word menu
select-word-menu:
  settings:
    #This is menu size
    size: 27
    #This is the slots that word will be on
    slots:
      - 11
      - 13
      - 15
  #This is word item
  word-item:
    material: PAPER
    enchanted: false

#This is spectate menu
spectate-menu:
  settings:
    #This is menu size
    size: 45
    #This is the slots that will be use to display the spectate games
    slots:
      - 10
      - 11
      - 12
      - 13
      - 14
      - 15
      - 16
      - 19
      - 20
      - 21
      - 22
      - 23
      - 24
      - 25
      - 28
      - 29
      - 30
      - 31
      - 32
      - 33
      - 34
    #This is spectate game item
    game:
      material: MAGMA_CREAM
      enchanted: false
  #This is the items which will display on spectate menu
  items:
    back:
      material: ARROW
      enchanted: false
      slot: 36
      command: drawit menu games

#This is color picker
color-picker:
  settings:
    #This is menu size
    size: 54
  #This is the items which will display in menu
  #Format: Slot; Display-name; Material; Data
  items:
    - 0; &7Orange; WOOL; 1
    - 1; &7Magenta; WOOL; 2
    - 2; &7Light Blue; WOOL; 3
    - 3; &7Yellow; WOOL; 4
    - 4; &7Lime; WOOL; 5
    - 5; &7Cyan; WOOL; 9
    - 6; &7Purple; WOOL; 10
    - 7; &7Blue; WOOL; 11
    - 8; &7Green; WOOL; 13
    - 9; &7Red; WOOL; 14
    - 10; &7Pastel Orange; STAINED_CLAY; 1
    - 11; &7Pastel Magenta; STAINED_CLAY; 2
    - 12; &7Pastel Light Blue; STAINED_CLAY; 3
    - 13; &7Pastel Yellow; STAINED_CLAY; 4
    - 14; &7Pastel Lime; STAINED_CLAY; 5
    - 15; &7Pastel Cyan; STAINED_CLAY; 9
    - 16; &7Pastel Purple; STAINED_CLAY; 10
    - 17; &7Pastel Blue; STAINED_CLAY; 11
    - 18; &7Pastel Green; STAINED_CLAY; 13
    - 19; &7Pastel Red; STAINED_CLAY; 14
    - 20; &7Gold; GOLD_BLOCK; 0
    - 21; &7Diamond; DIAMOND_BLOCK; 0
    - 22; &7Redstone; REDSTONE_BLOCK; 0
    - 23; &7Sponge; SPONGE; 0
    - 27; &7Pink; WOOL; 6
    - 29; &7Emerald; EMERALD_BLOCK; 0
    - 31; &7Black; WOOL; 15
    - 32; &7Brown; WOOL; 12
    - 33; &7Gray; WOOL; 7
    - 34; &7Light Gray; WOOL; 8
    - 35; &7White; WOOL; 0
    - 36; &7Pastel Pink; STAINED_CLAY; 6
    - 38; &7Iron; IRON_BLOCK; 0
    - 40; &7Pastel Black; STAINED_CLAY; 15
    - 41; &7Pastel Brown; STAINED_CLAY; 12
    - 42; &7Pastel Gray; STAINED_CLAY; 7
    - 43; &7Pastel Light Gray; STAINED_CLAY; 8
    - 44; &7Pastel White; STAINED_CLAY; 0

#This is player stats settings
stats:
  points:
    drawer:
      #This points will give to drawer when guesser guess the word
      per-right-word: 2
    guesser:
      #First guesser points
      '1': 10
      #Second guesser points
      '2': 8
      #Third guesser points
      '3': 6
      #Fourth guesser points
      '4': 4
      #Other guesser points
      other: 2

#This is player ranking settings
player-ranking:
  #The rank will display when player have between 0 and 250 points
  0-250:
    format: '&7Finger Painter'
  250-1000:
    format: '&6Crayon Set'
  1000-2500:
    format: '&dPaint Brush'
  2500-5000:
    format: '&bRaphael'
  5000-7500:
    format: '&5Kandinsky'
  7500-12500:
    format: '&aRembrandt'
  12500-20000:
    format: '&cManet'
  20000-40000:
    format: '&9Warhol'
  40000-70000:
    format: '&5Dali'
  70000-100000:
    format: '&6&lMonet'
  100000-150000:
    format: '&b&lMondrian'
  150000-200000:
    format: '&3&lLichenstein'
  200000-250000:
    format: '&e&lMichelangelo'
  250000-300000:
    format: '&e&lLeonardo da Vinci'
  other:
    format: '&a&lVincent van Gogh'
```