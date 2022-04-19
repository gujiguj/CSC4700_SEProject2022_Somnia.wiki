# User Interface - Daytime
## Stats Box
- Stress stat starts from 0 and goes to 100 (zero stress is good and 100 stress is very bad). Therefore the background of the progress bar should be green, and it fills up red. However, if this is set in this way in "Theme Overrides," it changes the other two stat bars to be this way as well so that they are all red at 100.
## Phone Menu
- ~~I have no idea how to center the icons. It's possible I should use something other than ItemListContainer.~~ Replaced the ItemListContainer implementation with a GridContainer/TextureButton implementation.
## Map
- The hover texture is wonky.

# Rhythm Game
- Opted to do a "reverse rhythm game" where the player dodges arrows instead for the sake of simplicity for the prototype