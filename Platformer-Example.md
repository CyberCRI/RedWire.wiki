## Memory

```coffeescript
  {
    gameState: "title"
  }
```

## Constants

```coffeescript
  { 
    levels: [
      {
        hero: 
          lives: 3
          position: [10, 50]
        enemies: [
          { 
            type: "goomba"
            position: [100, 50]
          },
          { 
            type: "goomba"
            position: [200, 50]
          },
          ...
        ]
        blocks: 
          bricks: [ [0, 50], [10, 50], [20, 50], ... ]
          ...
        ]
        size: [1000, 500]
      }
    ]
    sizes:
      hero: [10, 20]
      brick: [10, 10]
      goomba: [10, 10]
  }
```

## Assets

- images:
  - hero
  - goomba
  - brick
  - ...

## Transformers (functions)

- generateSafePosition()
- onScreen()
- hasWon()
- determineResultOfCollision()
- overlaps()

## Ios

- graphics
- keyboard

## Main board

- process: Switch on memory.gameState
    - title: 
        - process: Do for some time 
            - processor: Show title screen
        - set: memory.level = constants.levels[0]
    - win: 
        - process: Sequence
            - process: Do for some time 
                - processor: Show winning screen
            - set: memory.gameState = "title"
    - lose: 
        - process: Sequence
            - process: Do for some time 
                - processor: Show winning screen
            - set: memory.gameState = "title"
    - dead: 
        - process: Sequence
            - process: Do for some time 
                - processor: Show dying screen
            - process: Switch on (memory.level.hero.lives > 0)
                - true:
                    - set: 
                        - memory.level.hero.lives--
                        - memory.gameState = "play"
                        - memory.level.hero.position = transformers.generateSafePosition()
                - false:
                    - set: memory.gameState = "title"
    - play: 
        - processor: handle direction movement (keyboard)
        - processor: draw hero (graphics)
        - processor: draw background
        - bind: from memory.level.blocks.bricks where onScreen(brick.position, constants.sizes.brick) select brick 
            - processor: draw block (type = brick, position = brick.position)
        - bind: from memory.level.blocks.bricks where transformers.overlaps(memory.level.hero.position, constants.sizes.hero, brick, constants.sizes.brick]) select brick 
            - processor: handle block collision (memory.level.hero, brick)
        - bind: from memory.level.enemies where transformers.onScreen(enemy.position, constants.sizes[enemy.type)]) select enemy 
            - processor: draw enemy
        - process: If transformers.hasWon(memory.level.hero, memory.levels.size)
            - set: memory.gameState = "win"
        - bind: from memory.level.enemies where transformers.overlaps(memory.level.hero.position, constants.sizes.hero, enemy.position, constants.sizes[enemy.type)]) select enemy, index(enemy) as enemyIndex 
            - process: Switch on transformers.determineResultOfCollision(memory.level.hero, memory.enemy)
                - "kill":
                    - set: remove memory.level.enemies[enemyIndex]
                - "die":
                    - set: memory.gameState = "dead"
        - process: if !transformers.onScreen(hero.position)
            - set: memory.gameState = "dead"

