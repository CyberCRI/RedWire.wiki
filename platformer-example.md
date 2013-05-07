## Model

- hero
  - lives
  - position
- enemies
- blocks
- gameState

## Layout

- process: Switch on model.gameState
  - title: 
    - process: Do for some time 
      - action: Show title screen
    - set: model.hero.lives = constants.lives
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
      - process: Switch on (model.hero.lives > 0)
        - true:
          - set: 
            - model.hero.lives--
            - model.gameState = "play"
            - model.hero.position = generateSafePosition()
        - false:
          - set: model.gameState = "title"
  - play: 
    - action: handle direction movement (keyboard)
    - action: draw hero (graphics)
    - action: draw background
    - bind: from model.blocks where onScreen(block.position, block.size) select block 
      - action: draw block
    - bind: from model.enemies where onScreen(enemy.position, enemy.size) select enemy 
      - action: draw enemy
    - process: If hasWon(model.hero)
      - set: model.gameState = "win"
    - process: If hasDied(model.hero)
      - set: model.gameState = "dead"


## Notes for Yann:

- include debugging information:
  - patches sent to the model for a given action
  - patch conflict
  - syntax error
  - exception 
- include constants (similar to model, but cannot be changed by actions)
