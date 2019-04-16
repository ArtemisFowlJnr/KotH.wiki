### This post outlines how/where bot scripts should be saved. If I ever make a web scraper, it will use this. Meanwhile, the functions do still rely on it to some extent:

Files should be named in the form `botname__username.foo` (no spaces allowed). They should be placed in a folder in the directory of the controller, named `bots`<sup>*1</sup>.

<sub><sup>*1</sup> this is with the very basic code used so far, it is likely that the bot location will become changeable.</sub>