# class Game
## Properties:
canvas - current canvas that is being rendered to.
audioElement - the audio tag that Cattail uses to play audio.
context - canvas context.
graphicsContext - [[Graphics]] context.
audio - [[CattailAudio]] object.
entities - A list of all gameobjects currently in the game.
fps - 60 fps by default, can be changed by diving the number by 1000. (1000/60 = 60 fps)
currentLoop - doesn't do anything.
deltaTime - need I say more?
## Functions
constructor (size? : Vector2, backgroundColour? : Colour) - creates the canvas of specified size, initializes the auddio element, gets the context, creates the graphics context, creates the audio object, and initializes the entities list.
