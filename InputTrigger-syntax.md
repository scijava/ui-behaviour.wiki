## General
ui-behaviour is a library for binding behaviours by keys or mouse-actions. The idea is similar to Swing's `InputMap`/`ActionMap` framework. The difference is that actions are atomic while behaviours (possibly) stretch over a period of time. For example, a `DragBehaviour` is initialized (_e.g._, with a mouse click) at certain coordinates, goes through a series of coordinate updates, and then ends (when the mouse is released).

The combination of modifiers, keys, mouse buttons _etc._ that initiates a behaviour is called a "trigger" and is constructed from a string description.

The basic syntax for a trigger description is a sequence of modifier and key names separated by spaces.
Examples are "SPACE", "button1", "shift alt scroll", "ctrl F G".