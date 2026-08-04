---
type: Sehnsucht Feature
Status: Draft
---
# Dynamic Scene Composition

Codename: Lorenzetti

### What is it

A scene is a contextual environment where/when certain things happen or are available. 

#### Example:

A game has a playing area. A few GUI elements indicate progress and state. Whenever the player hits a certain key, the options screen appears.

Now it would be possible to create to scenes – one for the playing area and the GUI, another for the options screen. Both are linked to each other within a scene graph and switch vice-versa depending on a definition how to switch between them.

Or you have them together in one scene where the options screen is just another layer on top of the playing area.
