## Class Diagram Draft
![Draft Class Diagram](https://user-images.githubusercontent.com/60374568/156645294-817cd611-4bd0-455a-abfd-bc4ac2984973.jpg)

The App is divided in 2 independent Modules: App and Game:

### App
The general App UI like starting menu, settings and results. use a MVVM Pattern structure.

### Game 
The real game, where every object with logic have Logic Object ex: Scene, Player, Enemy. And are all connected to Scene Life cycle. The Game Module also follows a MVVM Pattern design structure.

### Etc
All dependency objects, even singletons, are all injected and protocol based.