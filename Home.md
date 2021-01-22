Welcome to the MachineLearning_Project wiki!

Resources

* [Build a Zerg Bot with PySC2 2.0](https://itnext.io/build-a-zerg-bot-with-pysc2-2-0-295375d2f58e)

* [Psuedo Official Documentation](https://github.com/Blizzard/s2client-proto/blob/master/docs/protocol.md)

y, x = (obs.observation["feature_screen"][_PLAYER_RELATIVE] == _PLAYER_NEUTRAL).nonzero()

There are ~25 feature layers broken down between the screen and minimap and exposed as feature_screen and feature_minimap.
 
 player_relative: Which units are friendly vs hostile. Takes values in [0, 4], 
 denoting [background, self, ally, neutral, enemy] units respectively.