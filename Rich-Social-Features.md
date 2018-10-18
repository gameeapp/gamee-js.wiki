* [Save State](#save-state)
* [Replay and Ghost Mode](#replay-and-ghost-mode)
* [Social data in games](#social-data-in-games)
* [Friend's Save State](#friends-save-state)
* [Usage of G-coins in games](##usage-of-g-coins-in-games)
* [Rewarded Ads in games](#rewarded-ads-in-games)
* [Request Player information](#request-player-information)
* [Battle mode - Context](#battle-mode-context)
* [Sharing/Sending of content from games](#sharingsending-from-games)
* [Level creator to Battles](#level-creator-to-battles)

#Support of Rich Social Features by platform

![Platform Features](https://github.com/gameeapp/gamee-js-docs/blob/master/assets/platform-features/platform-features-support.png)

# Save State

Enables you to save progress of the game even after player leaves the game. This adds a possibility to:

* Make your game level based
* Save the progress of user
  * Unlocking achievements
  * Collecting of in game currency
* Have a shop in the game with
  * Skins
  * Characters
  * New weapons
  * And other unique game content

All of this makes player's experience deeper and richer and leads to better retention.

![Save State](https://github.com/gameeapp/gamee-js-docs/blob/master/assets/rich-features/save-state.jpg)

[Documentation for the implementation](https://github.com/gameeapp/gamee-js/wiki/Advanced-usage#gameerequestplayersavestate)

***

# Replay and Ghost Mode

If your game supports replays, players can watch how others played and comment on it. Player shares it with a high score. After that, it's visible in the feed. Other players can access replay in the feed and watch a gameplay of their friends.

Ghost mode is extra feature that enables your game to save level configuration and allow others to enter it while playing versus a "ghost" from the original gameplay. Imagine that your players could play against their favorite youtuber!

![Replay and Ghost mode](https://github.com/gameeapp/gamee-js-docs/blob/master/assets/rich-features/replays-ghost-mode.jpg)

This feature supports youtubers (influencers) and other influencers and gives them space to create more interesting content for their followers inside your game.

**Which games are suitable for replays and ghost mode?**

With shorter gameplay time and packed with action. That's what makes games interesting to watch in replays. If you want to include ghost mode, there has to be a character or another object controlled by a player. Otherwise there isn't anything to play against.

[Documentation for the implementation](https://github.com/gameeapp/gamee-js/wiki/Advanced-usage#gameerequestplayerreplay)


***

# Social data in games

It's possible to display scores with avatars of players friends inside the game. This make your game more entertaining and competitive.

![Social data](https://github.com/gameeapp/gamee-js-docs/blob/master/assets/rich-features/social-data.jpg)

[Documentation for the implementation](https://github.com/gameeapp/gamee-js/wiki/Advanced-usage#gameegamesave)

***

# Friend’s save state

Thanks to this features the game is able to load data about my friend's characters, progress and other special content they already unlocked in games. 

**This information can be used for:**

* Just info - how good are my friends, what they already have and I don't. There should work the social status effect → I want to have more than others
* Coop mode → the character of my friend could help to me to beat the boss (for example as a power-up for rewarded ad), or I could borrow him..
* Competition mode → I could play against the character of my friend (the character would a bot)

[Documentation for the implementation](https://github.com/gameeapp/gamee-js/wiki/Advanced-usage#gameerequestplayersavestate)


***

# Usage of G-coins in games
G-coins is the currency of GAMEE platform. User can win G-coins on the platform (battles, level-ups. referral). 

These coins can be spent in games for:

* Customizations
* Starter packs
* Possibility to create some special battle with my save state or other custom data

![Coins](https://github.com/gameeapp/gamee-js-docs/blob/master/assets/rich-features/coins-usage.jpg)

[Documentation for the implementation](https://github.com/gameeapp/gamee-js/wiki/Advanced-usage#gameepurchaseitem)


***

# Rewarded ads in games
The most effective way how developers can monetize their games. 

Watch the ad to get something special:

* Upgrade
* Customization
* Extra life

![Rewarded ads](https://github.com/gameeapp/gamee-js-docs/blob/master/assets/rich-features/rewarded-ads.jpg)

[Documentation for the implementation](https://github.com/gameeapp/gamee-js/wiki/Advanced-usage#gameeloadrewardedvideo)


***

# Request Player Information
Thanks to this method we can finally show also show info about me (as player):

* Name
* Profile picture
* My score
* Amount of coins


[Documentation for the implementation](https://github.com/gameeapp/gamee-js/wiki/Advanced-usage#gameerequestplayerdata)


***

# Battle mode (Context)

Platform is able to give info to game that it has been open in battles. Thanks to this feature we're able prepare better experience more fit to battles.

![Battle Mode](https://github.com/gameeapp/gamee-js-docs/blob/master/assets/rich-features/battle-mode.jpg)

[Documentation for the implementation](https://github.com/gameeapp/gamee-js/wiki/Advanced-usage#gameegameinit-adv)


***

# Sharing/sending from games

Developers of games are finally able to influence the reach of their games. Users on the other side can boast about their successes from games and share them with friends. 

**User can share:**

* Picture generated from the game
* Copy
* Custom data - which can be part of the link

**User can share:**

* Sharing of successes - achievements in games
* Sharing of locked things to my followers
* Extra bonuses 

 ![Sharing from games](https://github.com/gameeapp/gamee-js-docs/blob/master/assets/rich-features/share-custom-feed2.jpg)

![Sharing from games](https://github.com/gameeapp/gamee-js-docs/blob/master/assets/rich-features/share-custom-feed.jpg)

[Documentation for the implementation](https://github.com/gameeapp/gamee-js/wiki/Advanced-usage#gameeshare)

***

# Level creator to battles

This feature gives power to our community to create an unique content and share into battles:
 
* Special level of the game created by user
* Usage of players save state → so all players can play the game with my progress
* Creator could be there ins the battle as hero 

![Level creator](https://github.com/gameeapp/gamee-js-docs/blob/master/assets/rich-features/share-custom-battle.jpg)

[Documentation for the implementation](https://github.com/gameeapp/gamee-js/wiki/Advanced-usage#gameeshare)