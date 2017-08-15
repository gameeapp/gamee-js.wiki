## Building the package

Game is uploaded to the GAMEE Platform as a zip package via private administration system. The package must contain the `index.html` file **in the root**. 

### Other rules

 - The package must contain gamee-js framework (latest version). Framework will guarantee the functionality on every platform that GAMEE covers. 
 - `index.html` can link to scripts, css files, images and other data files in the package. It is expected `index.html` will point to `gamee-js.min.js` too. 
 - Package size is limited to 5MB. 
 - Accessing to the cookies, local storage etc. is prohibited. Attempts will result in unspecified behavior on various platforms. Use the [platform features](https://github.com/gameeapp/gamee-js/wiki/advanced-usage#gameegamesave) instead. 
 - Using javascript features is limited by the webview capabilities of the platforms. Stick to the widely supported javascript functionality only.  

## Functionality on the platform

Each game on the GAMEE Platform is supposed to have the specific life cycle. Gamee-js framework offers features that allows to follow it. Game developer must implement them in order to make the game work within the GAMEE Platform. 
Implementation of these featuers is mandatory. Everything else is optional. 

### The basic Life cycle

![](https://github.com/EntityB/gamee-doc-dev/blob/master/assets/life-cycle.jpg?raw=true)

1. Player selects the game from GAMEE app (or starts the game from web|bot). Player will enter the game lobby. 
2. Inside the game lobby the data are being downloaded with visible percentual progress. 
3. Once are data loaded your `index.html` file is executed. GAMEE Platform waits for the signal to continue. During this process your game can execute scripts and prepare for running. What player sees is the spinning circle now without the percentual value.  
4. Once your scripts are ready the game should notify the GAMEE Platform with the ready signal. The platform reacts with showing the play button to the player. Clicking the button will start the game session. 
5. Once player hits the button the GAMEE Platform notifies the game with the start signal and removes the game lobby overlay. Game should start. Interaction with the player is now in your hands. There is still a top bar which belongs to the GAMEE Platform and can't be controlled or removed. Based on the controller you chose there can also be an additional bottom part with the controller buttons. 
During the session your game is supposed to notify the platform with score updates. New score will reveal in the top bar. 
6. During the game session player can hit _the tripple dot_ in the right top corner. Then GAMEE Platform notifies the game with pause signal and put the overlay on the screen. Game shouldn't continue. Player can choose to go back to the game session. If he does GAMEE Platform notifies the game with resume signal. Game should continue. 
7. During the paused session player can mute & unmute the sound. This will cause the GAMEE Platform to send the notification with mute or unmute signal. Game should mute or unmute the sound completely. 
8. Once you want to end the game (due to player death for example) the game should notify the platform with gameover signal. The GAMEE Platform will react with showing the overlay to the player. Player is back in the game lobby where is the replay button. When the player hits the button the GAMEE Platform will notify the game with a new start signal which should be resolved as the step 5. 

## The code integration

Gamee-js framework exposes the `gamee` object only. The most of the `gamee` object methods requires callback as one of the input arguments so it is the standart request & response mechanism. Sometimes response doesn't containt any useful information and the callback might be ommited. 