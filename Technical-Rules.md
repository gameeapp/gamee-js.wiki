This page describe the set of technical rules game must follow to be accepted on GAMEE platform. 
It will make game to run properly and fast in every environment. 

> This section is under the construction. 

## Follow the API states

Game must reflect different states in logic way. Specifically:
 - After the restart, game must start new session correctly without any glitches and not being malformed by previous session. 
 - After pause, if audio is on, it should be limited or muted the way acceptable for a player, apply similar to turning audio on.
 - Do not call unacceptable messages in stages where it is not possible, for example don't set the score after the session ended, or before it started. 

## Choose game engine wisely

Our target is to deliver **60 FPS** game on low end devices with poor hardware capabilities. Performance is greatly affected with engine. 

 - Use one HTML5 `<canvas>` element and canvas only,
 - avoid any other html elements usage if possible,
 - limit CSS usage to the bare minimum, specificaly CSS3 animations, unless you know what are you doing, 
 - prefer `canvas2d API` and `webgl API` engines,
 - limit particle usage, complicated materials usage, various collision algorithms and other inconsistent functionalities,
 - avoid to use webgl extensions that are not widely supported.

> It is important to realize GAMEE is a platform running in more then 15 different enviroments. Some of them are older versions not being updated for a while. The fact that target Webview or browser supports a specific functionality doesn't imply it is performant implementation with desired precision and might cause your game to not work properly or fast enough. 

## Compression of code, compression of assets

We prefer you to work with 2 different build, development and production build. Development build should have unobstructed source code where it is possible to set debug points or come up with source map. 

Production build must use minified source code and graphic assets must come in atlas. It is allowed to use more then one audio file to guarantee compatibility due to not compatible codecs on Android and iOS. Maximum size of the images in the atlas must be equal or lower the real size it will appear in the game. 

## Javascript and HTML5 must be compatible

JS and other HTML5 functionality must fit with GAMEE environments. 

> Will be specified

## Game loading time

Games on GAMEE are meant to be instantly playable. Loading time and the size is crucial. 
Loading is separated into 4 sections, downloading, first initialization, new session loading and in game loading. 

### Downloading

Downloading speed is given by the final size of the production package of the game. The maximum size of the package can 5MB. But the (uncompressed) package should be as small as possible_*_. Package can contain not more then few javascript files, few atlas files or other components, few audio files, index.html file and one or none CSS file.

It is also important to choose the engine that can be compressed to minimum. If the engine eats more then half of the package something is not right. 

_* Compression is not important._ 

### First initialization

First initialization is the time from `downloading finished` to `game calls method gamee.gameReady`. Entire engine initialization must fit in. This value is measured in emulator and **must not exceed ~2500ms**. 

If game exceeds the loading time exception **can** be given for one of the reasons:
 - We find a game to complicated to load that fast, but good enough to be on GAMEE,
 - or you as game developer managed to limit the size of the assets significantly, but for the cost of the loading time.

#### Asynchronous sound loading

Due to extremly slow implementation of `decodeAudio` method on some of the target platforms, we allow to load the audio asynchronously so it doesn't slow down the loading time. 

This is not just allowed but **prefered way to load audio**. 

### Session loading

When starting a new game or restart, you probably need to create, recreate or destroy some objects. For that you have **~250ms**. After that period you are supposed to show to player something playable that he can observe or interact with. 

### In game loading

In game loading is the loading that you would need to do if player needs to swich from one content to very different content so you would need to destroy and create to many objects it would stop the game for a while. 

You must ask for exception with valid reasons to do that. 

## Performance independent gameplay results

Due to high variety of devices and battery saver modes, our players are often exposed to low performance up to 30 FPS. Core game mechanics must not be based on the frames rendering but the delta times instead. 

> Player must not be able to reach higher score due to low performance. 

## Linear scoring system

Our anti-cheating program is comparing the score of top players to identify cheaters. Cheaters are likely to have very different score per very different time compared to other players. In the game you should increase the score with linear rules, series of success should lead to higher score, but not extremly higher score. 

> There is always one that is the best, but because of huge amount of players on our platform, there is very likely other top players are able to reach the similar achievements in the game. And similar achievements should lead to similar score. 