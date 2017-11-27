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

_<Will be specified>_

## Game loading time



### asynchronní loading zvuku
## výsledky hraní nezávisle na výkonu zařízení
## lineární model score 