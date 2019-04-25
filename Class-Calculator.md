Calculator is a class that allows the user to create a custom functional instance of the yeetculator. Calcultor is located in _classes.py_ and inherits from _object_.

## Variables
> WINDOW_WIDTH, WINDOW_HEIGHT - controls width and height of the created window

> YEET - track whether or not the calculator is in yeet mode

> first - track whether or not the user has logged a variable 

> needClear - sets off automatic clear in the function _action(self,button)_ when its set to True

> meme_images - filenames of memes that can be rendered upon pressing YEET

> MEME - reference to currently rendered meme

> win - reference to the _graphics.py_ window of the calculator instance

> UI - reference to the rendered UI

> button_list - reference to the list of _graphics.py_ buttons of the calculator instance

> text - reference to the list of _graphics.py_ text of the calculator instance where the number is typed in. 

> textOperation - reference to the list of _graphics.py_ text of the calculator instance where the current operation is displayed. 

## Functions
    def __init__(self):
        """ initialize a new instance of a calculator """

    def swap(self, amount_swaps):
        """ swaps 2 button locations amount_swaps times"""

    def draw_button_list(self):
        """ draws every button from button_list to win """

    def action(self,button):
        """ Recieves text and executes command accordingly """





