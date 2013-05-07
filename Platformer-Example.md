## Model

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

## Tools (functions)

- generateSafePosition()
- onScreen()
- hasWon()
- determineResultOfCollision()
- overlaps()

## Services

- graphics
- keyboard

## Layout

- process: Switch on model.gameState
    - title: 
        - process: Do for some time 
            - action: Show title screen
        - set: model.level = constants.levels[0]
    - win: 
        - process: Sequence
            - process: Do for some time 
                - action: Show winning screen
            - set: model.gameState = "title"
    - lose: 
        - process: Sequence
            - process: Do for some time 
                - action: Show winning screen
            - set: model.gameState = "title"
    - dead: 
        - process: Sequence
            - process: Do for some time 
                - action: Show dying screen
            - process: Switch on (model.level.hero.lives > 0)
                - true:
                    - set: 
                        - model.level.hero.lives--
                        - model.gameState = "play"
                        - model.level.hero.position = tools.generateSafePosition()
                - false:
                    - set: model.gameState = "title"
    - play: 
        - action: handle direction movement (keyboard)
        - action: draw hero (graphics)
        - action: draw background
        - bind: from model.level.blocks.bricks where onScreen(brick.position, constants.sizes.brick) select brick 
            - action: draw block (type = brick, position = brick.position)
        - bind: from model.level.blocks.bricks where tools.overlaps(model.level.hero.position, constants.sizes.hero, brick, constants.sizes.brick]) select brick 
            - action: handle block collision (model.level.hero, brick)
        - bind: from model.level.enemies where tools.onScreen(enemy.position, constants.sizes[enemy.type)]) select enemy 
            - action: draw enemy
        - process: If tools.hasWon(model.level.hero, model.levels.size)
            - set: model.gameState = "win"
        - bind: from model.level.enemies where tools.overlaps(model.level.hero.position, constants.sizes.hero, enemy.position, constants.sizes[enemy.type)]) select enemy, index(enemy) as enemyIndex 
            - process: Switch on tools.determineResultOfCollision(model.level.hero, model.enemy)
                - "kill":
                    - set: remove model.level.enemies[enemyIndex]
                - "die":
                    - set: model.gameState = "dead"
        - process: if !tools.onScreen(hero.position)
            - set: model.gameState = "dead"

