## Basic Game Principles & Conditions

* **No intro in-game menu**. Players go directly to the game and our native UI guides them through the whole process.
* We prefer games that are **language independent**. You should not use too much text in your games.
* **No adult content**. Games have no age minimum so the content must be appropriate for all ages.
* Playable on iOS, Android and web. Since the games are coded in **HTML5 and Javascript** it has to work on every mentioned platform. For acceptance, the **game must comply** with the [Technical rules](https://github.com/gameeapp/gamee-js/wiki/technical-rules).
* Our default control system is **portrait fullscreen**. It's also possible to use some of our [predefined controllers](https://github.com/gameeapp/gamee-js/wiki/controllers).
* Games can use in game purchases (with G-coins - GAMEE currency) + can integrate rewarded ads for monetization.
* 5 MB maximum size. We want games to load quickly, even on slow connections. So please make your games as small as you can.
* Scoring has to be connected to our framework. Otherwise the game wouldn't be visible in our leaderboards.
* The game-play should be **addictive - simple to understand, hard to master**.
* We highly recommend to build in the game **feeling of progress** around the simple game-play which could increase the **retention** and the **lifetime** of the game.


## Assets

To add your game to GAMEE, you need to provide us with a few additional assets. Please follow our guidelines while making them.


### GAMEE App

**Cover** (640x640px)

Main visual representation of the game. It should include its name and some clue on it's theme.

![Game Cover Image](https://github.com/gameeapp/gamee-js-docs/blob/master/assets/game-assets/cover-image.jpg)


**Social Picture** (600x315px)

Is a games preview on social networks and Kik messenger. It has to include play button and GAMEE logo.

![Social Cover Image](https://github.com/gameeapp/gamee-js-docs/blob/master/assets/game-assets/social-cover-full.jpg)



### Web & Bots (Telegram, Viber, Messenger, Kik)

If you want your game to appear on our [web](https://gameeapp.com), [Telegram](https://telegram.me/gamee), [Viber](https://chats.viber.com/gamee/+/en) , [FB Messenger](http://m.me/gameeapp) and Kik messenger, you have to include following assets 

**Cover** (640x360px)

In-game screen with GAMEE logo.

![Social Cover Image](https://github.com/gameeapp/gamee-js-docs/blob/master/assets/game-assets/social-cover.jpg)

**Gif** (320x180px)

![Game gif](https://github.com/gameeapp/gamee-js-docs/blob/master/assets/game-assets/game-gif.gif)



## Bonus Features
 
These features are optional but will make your game more engaging and attract more players.
 

### Save State
 
Enables you to save progress of the game even after player leaves the game. This adds a possibility to make your game level based. You can also work with unlocking achievements, skins and other collectibles in the game that makes players experience deeper and richer. All of this leads to better retention.

![](https://github.com/EntityB/gamee-doc-dev/blob/master/assets/Save%20State.png?raw=true)


### Replay and Ghost Mode
 
If your game supports replays, players can watch how others played and comment on it. Player shares it with a high score. After that, it's visible in the feed. Other players can access replay in the feed and watch a gameplay of their friends.

Ghost mode is extra feature that enables your game to save level configuration and allow others to enter it while playing versus a "ghost" from the original gameplay. Imagine that your players could play against their favorite youtuber!


![](https://github.com/EntityB/gamee-doc-dev/blob/master/assets/Replays%20and%20Ghost%20mode.png?raw=true)


This feature supports youtubers and other influencers and gives them space to create more interesting content for their followers inside your game.

**Which games are suitable for replays and ghost mode?**

With shorter gameplay time and packed with action. That's what makes games interesting to watch in replays. If you want to include ghost mode, there has to be a character or another object controlled by a player. Otherwise there isn't anything to play against.



### Avatars and Scores
 
It's possible to display scores with avatars of players friends inside the game. This make your game more entertaining and competitive.

![](https://github.com/EntityB/gamee-doc-dev/blob/master/assets/Avatars%20in%20games.png?raw=true)