Each game on the GAMEE Platform is supposed to have the specific life cycle. Gamee-js framework offers features that allows to follow it. Game developer must implement them in order to make the game work within the GAMEE Platform. 
Implementation of these featuers is mandatory. Everything else is optional. 

## Life cycle

![](https://github.com/EntityB/gamee-doc-dev/blob/master/assets/life-cycle.jpg?raw=true)

1. Player selects the game from GAMEE app (or starts the game from web|bot)
2. Game data are being downloaded with visible percentual progress. 
3. Your `index.html` file is executed. GAMEE Platform waits for the signal to continue. During this process, your game can execute scripts and prepare for running. 
4. GAMEE Platform received the signal from the game, that is ready to run the game lobby, showing the play button to the player. 
5. Once player hits the button, GAMEE Platform will send the start signal to the game, that the lobby should start, and removes the overlay. The game should start. There is still the top bar which belongs to the GAMEE Platform and can't be controlled from the game. 
6. Player can trigger the pause using GAMEE Platform buttons. If the pause is triggered GAMEE Platform sends the signal to the game and shows the overlay. Game should pause the lobby immidiately. Player can navigate in the overlay to mute/unmute the sound and GAMEE Platform sends mute/unmute signal to the game. Player can navigate to resume button and then GAMEE Platform sends resume signal to the game and removes the overlay. 
7. After player loses in the game lobby, game sends the GAMEE Platform game over signal and then it should wait. GAMEE Platform shows the overlay with the replay button. If the player hits the replay button, GAMEE Platform sends the start signal to the game and process continues with step 5. 