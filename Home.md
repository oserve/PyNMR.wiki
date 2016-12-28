Welcome to the PyNMR wiki!

Here are a few hints on the way I program this plugin.

#Python:
Since this is plugin of a python based software, the use of a python script is kind of mandatory. The other mandatory thing is the python version : 2.7.X, there is nothing I can do about that. I wish the developers of Pymol switch to python 3.X.
I started this program as a simple python script, and while discovering python programming I extended the capacity and usability of the plugin and hopefully its quality of programming. Since I have been working for several years one this pet project, their might be some unequal quality of programing.

I use home-brew on my mac with the latest possible versions of all required libs and python.

#Philosophy:
I have been influenced by objective-c programming, so, I am trying to apply MVC pattern wherever it makes sens.
I am trying to have as little as possible dependences towards Pymol, since this plugin might be usable on similar software and that pymol is still under active development and I can not guess its evolution especially regarding its API.
Of course, decoupling interfaces and engine is mandatory.