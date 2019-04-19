PyGame is best run with Python versions 3.6+

Install it in the virtual environment

https://www.pygame.org/wiki/GettingStarted

```
python3 -m pip install -U pygame --user
```
To see if it works, run one of the included examples:
```
python3 -m pygame.examples.aliens
```
To see the source code examples included, find them on gitHub here: 
https://github.com/pygame/pygame.git

To run the examples from the terminal, in your virtual environment, type "Python filename.py"

## Game Development in Python & PyGame

https://youtu.be/ujOTNg17LjI

## Connect4 GUI

https://inventwithpython.com/blog/2011/06/10/new-game-source-code-four-in-a-row/
http://inventwithpython.com/fourinarow.zip

## Setting up

PyGame docs here: https://www.pygame.org/docs/ref/surface.html

1. Import the modules and libraries

```
import  pygame
from pygame.locals import *
import connect4.py
```

2. Define main()
```
def main():

pygame init()

# code here
if __name__ == '__main__':
    main()
```
3. Define display variables as constants outside def main():
```
WINDOWWIDTH = 640 # width of the program's window, in pixels
WINDOWHEIGHT = 480 
```

4. To keep the display open you need a loop:

```
While True:
   pass
```

5. To display the window, you need a flip function:
```
pygame.display.flip()
```

6. To make sure you can quit, set a loop:
```
 while running:
    for event in pygame.event.get()
```

7. Adding a box to the display:
```
pygame.Rect(left, top, width, height)
```

This code creates a black display with a white square box in it:
```
import pygame
from pygame.locals import *
# import sys
# import os
#
# sys.path.insert(0, os.path.abspath("lib"))
# import connect4 as c4
WINDOWWIDTH = 400
WINDOWHEIGHT = 400
BOARDWIDTH = 7
BOARDHEIGHT = 6


def main():
   global DISPLAYSURF
   background_colour = (1,1,1)
   (width, height) = (300, 200)
   DISPLAYSURF = pygame.display.set_mode((width, height))
   pygame.display.set_caption('Tutorial 1')
   DISPLAYSURF.fill(background_colour)
   board = pygame.Rect((25,25),(50,50))
   pygame.draw.rect(DISPLAYSURF,(255,255,255), board)
   pygame.display.flip()
   running = True
   while running:
       for event in pygame.event.get():
           if event.type == pygame.QUIT:
               running = False

if __name__ == "__main__" :
   main()
```

8. To add an image, import it, then load it into spacce with use .blit(image) method:

```
IMAGE = pygame.image.load("image path")
DISPLAYSURF.blit(IMAGE, (100, 100))
```

9. To display the image multiple times we use a while loop, and inside that loop we called ```DISPLAYSURF.blit(IMAGE, (i*100, j*100))```
```
while i <7:
   while j < 8:
      DISPLAYSURF.blit(IMAGE, (i*100, j*100))
    j += 1
  i += 1
j = 1 # resets the while loop
```
10. Adding tokens, moving tokens into the board

   create a game object inside of main()
```
game = c4.conect4()
```
   create an event listener for MOUSEBUTTONDOWN inside while running == true
```
while running:
  for event in pygame.event.get():
  if event.type == pygame.QUIT:  <<< this is hitting the "x" button to close the window
  running = False
  if event.type == MOUSEBUTTON:  <<< if we click on a button
   print(event.pos[0])
   if eventpos([0]) < 200 and eventpost([0]) > 100
   <this is the first button in column 1>
```
```print(event.pos)``` <<< will give us the position of the mouseclick. We want to put events at the top of each column. 




