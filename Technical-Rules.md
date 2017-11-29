This page describes the set of technical rules a game must follow to be accepted on the GAMEE platform. 
It will make the game run properly and fast in every environment. 

> This section is under construction. 

## Follow the API states

The game must reflect different states in a logical way. Specifically:
 - After the restart, the game must start a new session correctly without any glitches and not be malformed by the previous session. 
 - After the pause, if audio is on, it should be limited or muted the way acceptable for a player, apply similarly to turning audio on.
 - Do not call unacceptable messages in stages where it is not possible, for example don't set the score after the session ended, or before it started. 

## Choose game engine wisely

Our target is to deliver a **60 FPS** game on low-end devices with poor hardware capabilities. Performance is greatly affected with an engine used. 

 - Use one HTML5 `<canvas>` element and canvas only,
 - avoid any other HTML elements usage if possible,
 - limit CSS usage to the bare minimum, specifically CSS3 animations, unless you know what are you doing, 
 - prefer `canvas2d API` and `WebGL API` engines,
 - limit particle usage, complicated materials usage, various collision algorithms and other inconsistent functionalities,
 - avoid using WebGL extensions that are not widely supported.

> It is important to realize GAMEE is a platform running in more than 15 different environments. Some of them are older versions not being updated for a while. The fact that target Webview or browser supports a specific functionality doesn't necessarily mean that all the components will be implemented perfectly and precisely. Such an assumption might cause your game to not work properly or fast enough.


## Compression of code, compression of assets

We prefer for you to work with 2 different builds, the development and the production build. The development build should have an unobstructed source code where it is possible to set debug points or come up with a source map. 

Production build must use minified source code and graphic assets must come in an atlas. It is allowed to use more than one audio file to guarantee compatibility due to not compatible codecs on Android and iOS. The maximum size of the images in the atlas must be equal or lower to the real size it will appear in the game. 

## Javascript and HTML5 must be compatible

JS and other HTML5 functionality must fit with GAMEE environments. 

> Will be specified

## Game loading time

Games on GAMEE are meant to be instantly playable. Loading time and the size are crucial. 
Loading is separated into 4 sections, downloading, first initialization, new session loading and in-game loading. 

### Downloading

Downloading speed is given by the final size of the production package of the game. The maximum size of the package is 5MB. But the (uncompressed) package should be as small as possible _*_. The package can contain no more than a few javascript files, a few atlas files or other components, a few audio files, an index.html file and one or none CSS file.

It is also important to choose the engine that can be compressed to minimum. If the engine eats more than half of the package something is not right. 

_* Compression is not important._ 

### First initialization

First initialization is the time from `downloading finished` to `game calls method gamee.gameReady`. The entire engine initialization must fit in. This value is measured in the emulator and **must not exceed ~2500ms**. 

If the game exceeds the loading time, an exception **can** be given for one of the reasons:
 - We find a game too complicated to load that fast, but good enough to be on GAMEE,
 - or you as a game developer managed to limit the size of the assets significantly, but for the cost of the loading time.

#### Asynchronous sound loading

Due to an extremely slow implementation of the `decodeAudioData` method on some of the target platforms, we allow loading the audio asynchronously so it doesn't slow down the loading time. 

This is not just allowed but **the preferred way to load audio**. 

### Session loading

When starting a new game or restart, you probably need to create, recreate or destroy some objects. For that, you have **~250ms**. After that period you are supposed to show something playable that the player
 can observe or interact with. 

### In-game loading

In-game loading is the loading that you would need to do when the player switches to such different content that you would need to destroy and create so many objects it would stop the game for a while.


You must ask for the exception with valid reasons to do that. 

## Performance independent results

Due to the high variety of devices and battery saver modes, our players are often exposed to low performance up to 30 FPS. Core game mechanics must not be based on the frames rendering but the delta times instead. 

> The player must not be able to reach a higher score due to low performance. 

## The linear score system


Our anti-cheating program is comparing the scores of top players to identify cheaters. Cheaters are likely to have a very different score per very different time compared to other players. In the game you should increase the score according to linear rules; a series of successes should lead to a higher score, but not extremely higher. 

> There is always one that is the best, but because of the huge amount of players on our platform, it is very likely other top players are able to reach similar achievements in the game. And similar achievements should lead to similar score. 
