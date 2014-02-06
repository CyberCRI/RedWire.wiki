##1. birds.booyah

        root = 
          inSequence
            # Load assets
            - duplicate
              - showHtml template=config:loadingTemplate, parent="#body"
              - inParallel
                - loadAssets assets=config:assets, percentDone=memory:loadingPercent
                - updateHtml template=config:loadingTemplate, percentDone=memory:loadingPercent
    
            # Play game
            - when condition=memory:showing
              "splash": runSplashScreen
              "select": runLevelSelection
              "level": runLevel

        runSplashScreen=
          inParallel:
            - canvas.animateSprite spriteSheet=asset:splash, canvas="canvas"
            - canvas.listen canvas="canvas"


##2. ballExample.booyah

        # TODO: try as JSON or JS


        # Config

        config = 
          gunPos = Vec2(400, 300)



        # Controllers/processors/doers/tasks

        processorTree = 
          once # or "untilDone"
            loadAssets
          makeBalls where parentMemory is $balls

          foreach($balls, simulateBall ball) 
          foreach($balls, killBall ball) 
          foreach($balls, ui.canvas.draw where image is $assets.ballImage, position is ball.position, canvas is $canvasStream

          base.group
            moveGun where keyboard=$keyboard
            ui.canvas.draw where image is $assets.gunImage, position is config.gunPos, canvas is $canvasStream, rotate is math.makeRotation(position, config.gunPos)
            when gun.fired==True
              addToStream where stream is $soundStream, sound is $assets.fire 

          ui.canvas.draw where stream=$canvasStream, canvas="canvas" # TODO: how to handle referencing the dom?
          ui.sound.play where stream=$soundStream, volume=0.7

          input.updateKeyboard memory=$keyboard
          input.updateMouse memory=$mouse

        bye

        # Memories 

        memoryTree =
          keyboard : input.Keyboard
          mouse : input.Mouse
          balls : base.Group type=Ball
          gun : Gun
          assets : base.AssetStore
          # could these just be a basic "stream" type
          canvasStream : ui.canvas.Stream
          soundStream : ui.sound.Stream 

        # Data types

        class Ball =
          position : Vec2
          timeLaunched : int
          height : int
          x : number

        class Gun = 
          aimAt : Vec2
          fired : boolean



##3. movieProcessors.booyah

        root = 
          sequence:
            # Init page
            - ui.html.show location = "body", html = config:baseTemplate # assets are not loaded yet
        
            - error.switch:
              try: sequence location = "main": # syntax problem here?
                # Show loading screen
                - ui.html.show html=config:loadingScreen
        
                - error.restart (times=1, memory:host=config:fallbackHost):
                  - loadGame
        
                # Show game
                - watch memory:status.paused:
                  true:
                    ui.html.show html=asset:pauseScreen
                  false:
                    sequence (loop = true):
                      # Show intro
                      ui.html.show html=asset:introScreen
                      # Show scene a
                      ui.html.show html=asset:sceneA
                      # Show credits
                      ui.html.show html=asset:credits
        
              onError:                 ui.html.show html=config:errorScreen
        
        # This is composed processor  
        loadGame =     
          # Format loading screen
          - ui.html.show 
          (
            html = assets:loadingScreen
            output = memories:loadingScreen
            locals = 
              loadingPercent = memory:status.loading
          )
        
          # Load assets
          - error.restart (times=3)
            - loadAssets toLoad="*", loadingPercent=memory:status.loading, host=memory:host



##4. optics.booyah

        # optics game example
        # single player version


        # memory

        levelComplete: 
          { type: "Boolean", value: false }
        pieces: 
          buttonStatus: "ready"
        selectedPiece: null
        lightPath: null
        boardSize: ""
        targetPiece: null
        sprites: []


        # processor tree

        root = 
          inSequence (loop: true) 
          {
            showIntroScreen
            playLevel
            showEnding
          }

        playLevel = 
          while(condition: not memoryRef("levelComplete"))
          {
            inSequence
            {
              # TODO: detectClicks
              bind(piece: eachof(memoryRef("pieces")))
                canvas.monitorCanvasButton(canvas: "#canvas", status: piece.buttonStatus)

              bind(piece: eachof(memoryRef("pieces")))
                watch(condition: piece.buttonStatus)
                {
                  pressed: 
                    setMemory(selectedPiece: referenceTo(piece))
                }

                # on drag/drop piece
                # on select piece

              computeLightPath(path: memoryRef("lightPath"), pieces: memoryRef("pieces"), boardSize: configRef("boardSize"))

              # detect win
              watch(condition: isPieceHit(memoryRef("targetPiece").get()))
              {
                true: setMemory(levelComplete: true)
              }

              # draw
              setMemory(sprites: [])
              call(function: clearCanvas, arguments: [config("canvasName")])

              bind(piece: eachof(memoryRef("pieces")))
                drawPiece({ piece: piece, sprite: insert(memoryRef("sprites")) })
              drawLight(pieces: memoryRef("pieces"), sprites: memoryRef("sprites"))
              drawControls(controls: memoryRef("controls"), sprites: memoryRef("sprites"))

              drawSprites(sprites: memoryRef("sprites"), canvas: config("canvasName"))
            }
          }



        # config sets

        levelComplete =
          levelComplete: true


        # processors

        memoryRef = (name) ->
          get() -> return memory.get(name)
          set(value) -> memory.set(name, value)

        insertInto = (array) ->
          get() -> return null
          set(value) -> array.push(value)




##5. movieExample.coffee

        # Movie example
        # Written in Coffeescript

        # these "declare*" functions can be called more than once, both to augment and modify current behavior

        B.setRootProcessor "movieProcessors.booyah"

        B.declareMemories
          status: new B.Object
            loading: new B.Number(0)
            paused: new B.Bool(false)
          html:
            loadingScreen: new B.String

        B.declareConfig
          assetMap:
            introScreen "in"

        B.declareAssets
          baseTemplate: 
            type: B.String
            url: "template.html"
          loadingScreen: "loading.html" # type auto-detection
          pauseScreen: "pause.html"
          introScreen: "intro.html"
          sceneA: "sceneA.html"
          sceneB: "sceneB.html"
          creditsScreen: "credits.html"


        # allows processor to be changed later
        B.defineProcessor "ui.html.show", 
          doc: "Shows HTML in the given location"
          parameterDefs:
            html: 
              type: B.String
              required: true # or the fact there is no default value implies required (but this means the default value for each type is not used)
            location: 
              type: B.String 
              default: "body"
              constant: true # means that changes to this parameter changes will be ignored
          updateFilter: ["memory"]
          requires: ["jquery"]
          update: (params) -> $(params.location).html(params.html)


        B.defineProcessor "ui.html.jade", 
          doc: "Compiles a template using the Jade template engine"
          parameterDefs:
            template: 
              type: B.String
              constant: true
            output: B.String # shorthand syntax
            dict: B.Object({}) # shorthand syntax
          requires: ["jade"]
          start: (params) -> 
            locals.compiledTemplate = jade.compile(params.template)
          updateFilter: ["memory"]
          update: (params) -> 
            params.output = temp.compiledTemplate(params.locals)
          unitTests: 
            "constant template": 
                inputParams:
                  template: "h1 Hello"
                outputParams:
                  output: "<h1>Hello</h1>"
            "locals in template": 
                inputParams:
                  template: "h1= Hello \#{name}"
                  locals:
                    name: "Jesse"
                outputParams:
                  output: "<h1>Hello Jesse</h1>"


        B.defineProcessor "watch",
          doc: "Activate a branch based on a condition"
          parameterDefs:
            condition: 
              type: B.Any
          start: () -> 
            # stop all children at start
            for name of childActivation then childActivation[name] = false
          updateFilter: ["memory"]
          update: (params) -> 
            childActivation[oldValue("condition")] = false

            if params.condition of childActivation
              childActivation[params.condition] = true
              return B.logInfo "Activated named child"
            else if "otherwise" of childActivation
              childActivation[params.condition].state = B.ProcessorState.RUNNING
              return B.logInfo "Activated the OTHERWISE case"
            else 
              return B.logWarning "value of condition '#{params.condition}' not found"
          invariant: 
            "only one processor is running": (childActivation) -> 
              count = 0
              for name, child of childActivation 
                if child.name.state == B.ProcessorState.RUNNING then count++
              return count <= 1
          unitTests:
            "the right processor is activated":
              input:
                params:
                  condition: "yes"
                childActivation: 
                  "yes": false
                  "no": false
              output:
                childActivation: 
                  "yes": true
                  "no": false
            "the otherwise processor is activated":
              input:
                params:
                  condition: "maybe"
                childActivation: 
                  "yes": false
                  "no": false
                  "otherwise": false
              output:
                childActivation:
                  "yes": false
                  "no": false
                  "otherwise": true


        B.defineProcessor "sequence",
          doc: "Do one processor after the other"
          parameterDefs:
            loop: B.Bool(false)
            runningChild: B.String()
          start: () -> 
            # stop all children at start
            for name of childActivation then childActivation[name] = false
          updateFilter: ["childActivation"]
          update: (params) -> 
            keys = Object.keys(childActivation)
            if params.runningChild == null
              params.runningChild = keys[0]
            else
              index = keys.indexOf(params.runningChild) + 1
              if params.loop
                index = index % keys.length
              else
                if index >= keys.length then return B.Processor.DONE
              params.runningChild = keys[index]

            childActivation[params.runningChild] = true


        B.defineProcessor "audio.playMusic",
          doc: "Plays a single music track"
          parameterDefs:
            music: B.String()
            fadeTime: 
              doc: "in milliseconds"
              type: B.Int(1000)
            fading: B.Enum(["in", "out", "none"])("none") # or could be done by a "delareEnum" globally
            startFadeTime: B.Int({ allowNull: true })
          directions: ["forward"]
          start: -> 
            locals.audio = null
            locals.fading = "none"
          stop: (params) -> 
            if locals.audio 
              params.fading = "none"
              locals.audio.pause()
          update: (params) ->
            if hasChanged("music") 
              if oldValue("music") then params.fading = "out"
              else then params.fading = "in"
              params.startFadeTime = gameTime() # or just gameTime as attribute

            if params.fading == "out"
              interpolate = (gameTime() - params.startFadeTime) / params.fadeTime
              if interpolate >= 1 
                params.fading = "in"
                params.startFadeTime = gameTime()
                locals.audio = null
              else
                locals.audio.volume = interpolate

            if params.fading == "in"
              if not locals.audio 
                locals.audio = assets.get(params.music) # or new Audio(params.music)
                locals.audio.addEventListener("ended", signalEvent("ended"))
                locals.audio.play()

              interpolate = (gameTime() - params.startFadeTime) / params.fadeTime
              if interpolate >= 1
                params.fading = "none"
                startFadeTime = null
              else
                locals.audio.volume = 1 - interpolate

            if locals.events:
              assert("is ended", locals.events[0] == "ended")
              locals.audio.play()


        B.defineProcessor "audio.playSound",
          doc: "Plays an MP3 clip once"
          parameterDefs:
            sounds: B.Queue(B.String())
          updateFilter: ["memory"]
          update: (params) ->
            for sound in params.sounds:
              assets.get(sound).play()
              # or new Audio(sound).play()
            sounds.empty() 


        B.defineProcessor "html.handleButton",
          doc: "" # TODO
          ports:
            selector: B.String()
            status: B.Enum(["disabled", "enabled", "pressed", "hover"])
          requires: [{ "jquery" : "$" }]
          directions: ["forward"]
          start: ->
          stop: ->
            if oldValue("selector") 
              $(oldValue("selector")).off("click mouseover mouseout", handler("onMouseEvent"))
          update: (values) ->
            if hasChanged("selector")
              $(oldValue("selector")).on("click mouseover mouseout", handler("onMouseEvent"))

            if hasChanged("status")
              switch values.status
                when "disabled" then $(values.selector)).attr("disabled", "disabled")
                when "enabled" then $(values.selector)).removeAttr("disabled")
            
            if locals.status
              values.status = locals.status
              delete locals.status
          handlers:
            onMouseEvent: (event) ->
              switch event.type
                when "click" then locals.status = "pressed"
                when "mouseover" then locals.status = "hover"
                when "mouseout" then locals.status = "enabled"


        B.defineIo "canvas",
          doc: "Detects all changes made to canvases"
          requires: ["jquery"]
          start: -> 
          stop: ->
          beforeLoop: ->
            locals.processorToPixels = {}
            locals.pixelToProcessors = {}
          afterLoop: ->
          beforeProcessor: (processor) -> 
            for canvas in $("canvas")
              # store canvas
              locals.imageData[canvas.id] = canvas.getImageData(canvas.width, canvas.height)
          afterProcessor: (processor) ->
            for canvas in $("canvas")
              oldImage = locals.imageData[canvas.id] 
              if locals.mode == "restore"
                canvas.setImageData(oldImage)
              else if locals.mode == "compare"
                # compare canvas
                newImage = canvas.getImageData(canvas.width, canvas.height)
                for i in [0..oldImage.data.length]
                  if oldImage.data[i] != newImage.data[i]
                    locals.processorToPixels[processor.id].push(i)
                    locals.pixelToProcessors[i].push(processor.id)
          drawGui: -> # TODO


        B.defineIo "audio",
          doc: "Detects all changes made to JS audio objects"
          start: -> 
          stop: ->
          assetCreated: (audio) ->
            locals.audioClips[audio.id] = 
              status: "loaded"
              progress: 0
              duration: 0
              processors: {}
            audio.addEventListener("ended", (event) -> locals.audioClips[audio.id].status = "ended")
            audio.addEventListener "playing", (event) -> 
              if locals.mode == "restore"
                audio.play()
              else if locals.mode == "compare"
                locals.audioClips[audio.id].status = "playing"
                locals.audioClips[audio.id].processors[audio.id] =
                  change: "played"
                locals.processorToAudios[locals.currentProcessor].push audio.id
            audio.addEventListener "paused", (event) -> 
              locals.audioClips[audio.id].status = "paused"
              locals.audioClips[audio.id].processors[audio.id] =
                change: "paused"
                locals.processorToAudios[locals.currentProcessor].push audio.id
            # ... for progress as well
          beforeLoop: ->
            locals.audioClips = {}
            locals.audioToProcessors = {}
          afterLoop: ->
          beforeProcessor: (processor) -> locals.currentProcessor = processor
          afterProcessor: (processor) ->
          drawGui: -> # TODO


        B.defineProcessor "net.twitter.followers",
          doc: "Fetches a list of twitter followers"
          parameterDefs:
            username: B.String()
            followers: B.Array(B.String())
          requires: ["jquery"]
          directions: ["forward"]
          start: -> 
          stop: -> 
          updateFilter = ["change:username", "handler"]
          update: (params) ->
            if hasChanged("username") and params.username != ""
              # TODO: cancel current request if username changes in the meantime
              $.ajax("http://twitter.com/...").done(handler("response")).fail(handler("error"))

            if locals.data
              params.followers = data
              delete locals.data

            if locals.error then throw locals.error
          handlers:
            response: (data) -> locals.usernames = data
            error: (err) -> locals.error = err


        B.defineProcessor "loadAssets",
          doc: "Loads all assets"
          directions: ["forward"]
          ports:
            toLoad: B.String({ default: "*"})
            percentComplete: B.Float({ min: 0, max: 1 })
          start: -> 
            # assuming a downloader like http://www.html5rocks.com/en/tutorials/games/assetmanager/
            locals.downloader = new AssetDownloader()
            # TODO: filter assets by "toLoad"
            for assetName, assetPath of assets then locals.downloader.queue(assetPath)
            locals.downloader.start()
          update: (params) ->
            if not locals.downloader.isDone() then return 

            for assetName, assetPath of assets then assets.set(assetName, locals.downloader.get(assetPath))
            return B.Processor.DONE


        B.defineProcessor "error.switch",
          doc: "Runs the try branch. If an error is found, runs the onError branch"
          start: ->
            children["try"].activated = true
          update: ->
            if children["try"].error then children["onError"].activated = true


        B.defineProcessor "error.restart",
          doc: "Restarts the child processor, up to a certain number of times"
          params:
            max: B.Int({ allowNull: true })
            timesRestarted: B.Int()
          start: ->
            params.timesRestarted = 0
          update:  ->
            if not children[0].error then return # TODO: add to updateFilter?

            if params.number != null and params.timesRestarted >= params.number then throw children[0].error

            children[0].activated = true
            params.timesRestarted++
          stop: ->


        B.defineProcessor "error.stop",
          doc: "Stops the error from bubbling further"
          start: ->
          update: -> 
            if not children[0].error then return # TODO: add to updateFilter?

            return B.Processor.DONE
          stop: ->



##6. opticsMainBoard.coffee
        
        processor: "inSequence"
        params: 
          loop: true
        children: [
            processor: "showIntroScreen"
            # ...
          ,
            processor: "while"
            params:
              condition: "not(memory('levelComplete'))"
            children: [
                bind: 
                  doc: "detect clicks"
                  from: 
                    piece: "memory('pieces')"
                  select: 
                    piece: "piece"
                children: 
                  processor: "watch"
                  params:
                    condition: "piece.buttonStatus"
                  children:
                    pressed: 
                      setMemory:
                        selectedPiece: "linkTo(piece)"
              ,
                processor: "computeLightPath"
                params:
                  path: "memory('lightPath')"
                  pieces: "memory('pieces')"
                  boardSize: "config('boardSize')"
              ,
                processor: "watch"
                params:
                  condition: "isPieceHit(memory('targetPiece').get())"
                children:
                  true: setMemory: levelComplete: true
              ,
                setMemory:
                  sprites: []
              ,
                call:
                  function: "clearCanvas"
                  arguments: ["config('canvasName')"]
              ,
                bind:
                  from: 
                    piece: "memory('pieces')"
                  where: "piece.isActive"
                  select: 
                    piece: "piece"
                children:
                  processor: "drawPiece"
                  params: { sprite: insert(memory("sprites")) }
              ,
                bind: 
                  sprites: "memory('sprites')"
                children: [
                    processor: "drawLight"
                  ,
                    processor: "drawControls" 
                    params: { "memory('controls')" }
                  ,
                    processor: "drawSprites"
                    params: { canvas: "config('canvasName')" }
                ]
            ]
          ,
            processor: "showEnding"
            # ...
        ]

##7. movieProcessors.xml

          <object id="loadingScreenLocals">
            <field loadingPercent="memory:status.Loading"/>
          </object> 

        <root>
          <sequence>
            <!-- Init page -->
            <ui_html_show location="body" html="asset:baseTemplate"/>
            <define location="main">
              <!-- Show loading screen -->
              <ui_html_show html="memory:loadingScreen"/>
              
              <parallel>
                <!-- Format loading screen -->
                <ui_html_jade template="asset:loadingScreen" output="memory:loadingScreen" locals="@loadingScreenLocals"/>

                <!-- Load assets -->
                <loadAssets toLoad="ALL" loadingPercent="memory:status.loading">
              </parallel>

              <!-- Show game -->
              <if condition="memory:status.paused">
                <!-- Show pause screen -->
                <ui_html_show html="asset:pauseScreen"/>

                <sequence loop="true">
                  <!-- Show Intro -->
                  <ui_html_show html="asset:introScreen" />
                  <!-- Show scene A -->
                  <ui_html_show html="asset:introScreen" />
                  <!-- Show credits -->
                  <ui_html_show html="asset:credits" />
                </sequence>
              </if>
            </define>
          </sequence>
        </root>



[GitHub Flow]: http://scottchacon.com/2011/08/31/github-flow.html
[Node.js]: http://nodejs.org/
[NPM]: https://npmjs.org/
[Coffeescript]: http://coffeescript.org/
[win-spawn]: https://npmjs.org/package/win-spawn
[Docco]: http://jashkenas.github.com/docco/
[Coffeescript Style Guide]: https://github.com/polarmobile/coffeescript-style-guide
[Javascript Style Guide]: http://google-styleguide.googlecode.com/svn/trunk/javascriptguide.xml#Naming
[Beck's Directive]: http://c2.com/cgi/wiki?MakeItWorkMakeItRightMakeItFast
[Rich Hickey's notions of simplicity]: http://www.infoq.com/presentations/Simple-Made-Easy
[Bret Victor's ideas on understanding programming]: http://worrydream.com/LearnableProgramming/