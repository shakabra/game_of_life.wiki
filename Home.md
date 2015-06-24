####Todo
- [ ] Modify the _initialize_ function to accept a sequence of blanks, newlines, and \<some character\> to setup the game.

- [ ] Add a feature to the _initialize_ function so that it can, at a user's option, either read the configuration from a file or accept input from the keyboard.
  * The first line of a configuration file will be a comment with the configuration name.
  * Each line after the first will represent a row of the configuration.
  * Each line will contain an `x` in living position and a blank in a dead position. 

- [ ] Add a feature so the user can write the end configuration into a file that can be edited and used to restart the game of Life. 

- [ ] Add a feature so that the user can request a help menu at any time. 

- [ ] Add a _step mode_ that explains every change made from generation to generation. 

- [ ] Use [Cursor Addressing](https://encrypted.google.com/#q=cursor+addressin) to make the Life method _print_ update the configuration instead of completely rewriting each generation. 

- [ ] Use gradient colors to show the age of individual cells.  


