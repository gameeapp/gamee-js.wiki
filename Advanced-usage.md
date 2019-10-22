GAMEE framework provides also other functionalities that might be helpful. Using them is optional.

* [gamee.gameInit](#gameegameinit-adv)
* [gamee.updateScore](#gameeupdatescore-adv)
* [gamee.gameSave](#gameegamesave)
* [gamee.requestBattleData](#gameerequestbattledata)
* [gamee.requestSocial](#gameerequestsocial)
* [gamee.requestPlayerData](#gameerequestplayerdata)
* [gamee.requestPlayerReplay](#gameerequestplayerreplay)
* [gamee.requestPlayerSaveState](#gameerequestplayersavestate)
* [gamee.purchaseItemWithCoins](#purchaseItemWithCoins)
* [gamee.purchaseItemWithGems](#purchaseItemWithGems)
* [gamee.logEvent](#gameelogevent)
* [gamee.loadRewardedVideo](#gameeloadrewardedvideo)
* [gamee.showRewardedVideo](#gameeshowrewardedvideo)
* [gamee.showSubscribeDialog](#showSubscribeDialog)
* [gamee.share](#gameeshare)
* [gamee.gameOver](#gameegameover-adv)
* [gamee.emitter](#gameeemitter-adv)

***

### <a name="gameegameinit-adv"></a>gamee.gameInit
In order to use some of the described functions, you must declare them first during gameInit in the gameCapabilities array. Allowed values are "saveState", "replay", "ghostMode","socialData","playerData","share","logEvents","rewardedAds", "coins" and "gems".


**Parameters**

* controller -**string**- Controller type
* controllerOptions -**json**- Controller options
* gameCapabilities -**string[]**- Required game capabilities
* callback -**callback**- Ready callback
* silentMode -**boolean**- (Optional) Required game capabilities


**Passing capabilities example**

```javascript
var capabilities = ["saveState", "replay", "ghostMode", "socialData","playerData","share",
"logEvents","rewardedAds","coins","gems"];
var silentMode = true; // default value when parameter is not passed as false

gamee.gameInit("FullScreen", {}, capabilities, function(error, data) {
    if(error !== null)
        throw error;

    var myController = data.controller;
    var sound = data.sound;

    // based on game capabilities, you will obtain additional data
    var saveState = data.saveState;  // contains data you previously saved
    var replayData = data.replayData;
    var socialData = data.socialData;
    var platform = data.platform; // contains the platform the player is using
                                  // it could be "android","ios","web","mobile_web"
    var country = data.country; // player country in ISO 3166-1 alpha-2
    var locale = data.locale; // contains the country and the language of the player
                              // for example "en_US","es_MX","pt_BZ"...
    var gameContext = data.gameContext; // contains the context of the game it could
                                        // be "normal" or "battle" or "group"
    var initData = data.initData; // json received if a player access the game through
                                  // a post made with the "gamee.share" function
    var playerMembershipType = data.playerMembershipType; // contains the membership type of the player
                                  // it could be "basic" or "vip"

    var environment = data.environment; // development/production
    var monetizationMethod = data.monetizationMethod; // coins/ads
    var monetizationCostCoins = data.monetizationCostCoins; // return integer or null
    var matchmakingUserID = data.matchmakingUserID; // UserId of user from notification click through
    var gameContextId = data.gameContextId;
... // your code that should make game ready
}, silentMode);
```

***

### <a name="gameeupdatescore-adv"></a>gamee.updateScore
`updateScore` can be used to send ghost score. Then score of the ghost is updated instead of score of the player. This signature can be used only in game with active ghost mode.

**Passing ghost score**

```javascript
// signature score, ghostSign, callback
gamee.updateScore(10, true, function(error) {
    if(error !== null)
        throw error;
});
```

***

### gamee.gameSave

* _saveState_ -**string**- Data you want to store from the game.

*Requires declared capability "_saveState_" during **gamee.Init**


**Simplest usage**

```javascript
gamee.gameSave("Data you want to save");
```

**Complete usage**

If ```opt_share``` param is true, platform will trigger screen asking player to share the progress with his actual score. The game must be paused during this process. The game continues when it receives a resume message.

```javascript
var dataToSave = {
    life: 95,
    score: 150
};

// Signature data, opt_share (default false), opt_callback
gamee.gameSave(JSON.stringify(dataToSave), true, function(error) {
    if(error !== null)
        throw error;
});
```

***

### gamee.requestBattleData
Will get data about a battle when the context is "battle". If the context is different, returns empty data.

**Parameters**

* callback -**callback**- callback

**Complete usage**

```javascript
gamee.requestBattleData(function (error, data) {

    if (!error && data) {
        console.log(data)
        /* {"battle":{"id":"35a0a5e9-868e-43e9-9cff-6415ec9c13fa","name":"Destroyer test","type":"energy-limited","endTime":"2019-06-05T08:02:13+00:00","usersCount":1,"extraPool":null,"author":{"id":1234,"firstname":"Name","lastname":"Lastname","nickname":"coolnickname","photo":"https://url.com","level":12,"levelTitle":"pro","globalScore":4428,"verified":true,"membership":"basic","iFollow":false,"followersCount":103,"pairedGroup":null}}}; */
    }
});
```

***

### gamee.requestSocial
Will get more social data about Gamee players. If the player is not logged in then the parameter **data.socialData.player** will be empty.

*Requires declared capability "_socialData_" during **gamee.Init**

**Complete usage**

```javascript
gamee.requestSocial(function (error, data) {
    if (data && data.socialData && data.socialData.friends) {
        data.socialData.friends.forEach(function (friend) {
            console.log(friend);
            // {name:"playerName", firstName: "John", lastName: "Wick", highScore:1000, avatar:url, userID: 123456, coins:1000}
    }

    if (data && data.socialData && data.socialData.player) {
        console.log(data.socialData.player)
        // {name:"playerName", firstName: "John", lastName: "Wick", highScore:1000, avatar:url, userID: 123456, coins:1000}
    }
});
```

***

### gamee.requestPlayerData
Will get information about the current logged in player. If optional parameter playerID is used, it will ger information about any specific player.

**Parameters**

* callback -**callback**- callback
* playerId -**number**- (Optional) Requested player id data

*Requires declared capability "_playerData_" during **gamee.Init**

**Complete usage**

```javascript
var playerId = 1234; // Optional
gamee.requestPlayerData(function (error, data) {

    if (data && data.player) {
        console.log(data.player)
        // {name:"playerName", firstName: "John", lastName: "Wick", highScore:1000, avatar:url, userID: 123456, coins:1000}
    }
}, playerId);
```

***

### gamee.requestPlayerReplay
Will get information for Replay Mode.

*Requires declared capability "_replay_" during **gamee.Init**

**Parameters**

* _userID_ -**number**- The unique ID of the player you want to get the Replay Data.

**Complete usage**

```javascript
gamee.requestPlayerReplay(usedID,function (error, data) {

    if (data) {
        var replayData = data.replayData.data
        var variant = data.replayData.variant
        // developer should use this data according to the game
    }
});
```

***

### gamee.requestPlayerSaveState
Will get save state of specific user.

**Parameters**

* _userID_ -**number**- The unique ID of the player you want to get the Save State.

*Requires declared capability "_saveState_" during **gamee.Init**

**Complete usage**

```javascript
gamee.requestPlayerSaveState(usedID,function (error, data) {

    if (data && data.saveState) {
        var saveState = data.saveState
        // developer should use this data according to the game
    }
});
```

***

### gamee.logEvent

Events that the developer can store so he would be able to see statistics of the game.

**Parameters**
* _eventName_ -**string**- The name of the event, shouldn´t be longer than 24 characters.
* _eventValue_ -**string**- The value of the event, shouldn´t be longer than 160 characters.

*Requires declared capability "_logEvents_" during **gamee.Init**

**Complete usage**

```javascript
gamee.logEvent("eventName","eventValue");
```

***

### gamee.loadRewardedVideo
Function used to load rewarded ads inside the game.
Using this function, you will know if there is any ad available and ready to be shown.

*Requires declared capability "_rewardedAds_" during **gamee.Init**

**Complete usage**

```javascript
var isVideoReady = false
gamee.loadRewardedVideo(function(error,data){
    if(data && data.videoLoaded){
        // video loaded and is ready to be shown using gamee.showRewardedVideo
        isVideoReady = true
    }else{
        // video not available
        isVideoReady = false
    }
})

```

***

### gamee.showRewardedVideo
Function used to show rewarded ads inside the games, you should load the video first using **gamee.loadRewardedVideo**.

*Requires declared capability "_rewardedAds_" during **gamee.Init**

**Complete Usage**

```javascript

if(isVideoReady){
    gamee.showRewardedVideo(function(error,data){
	if(data && data.videoPlayed){
            //video played => user should get reward
	}else{
	   //video not played / skipped => user should not get reward
	}
    })
}

```
***

### <a name="showSubscribeDialog"></a> gamee.showSubscribeDialog
Function used to show ___TODO_____
**gamee.showSubscribeDialog**.

**Complete Usage**

```javascript
gamee.showSubscribeDialog(function (error, data) {
   if (!error && data && data.vipPurchased) {
      // VIP purchased
   }
});

```

***
### <a name="purchaseItemWithCoins"></a> gamee.purchaseItemWithCoins
Function used to purchase items inside the game using GAMEE Coins.

**Parameters**

* _coinsCost_ -**number**- The cost of the item.
* _itemName_ -**string**- The name of the item.
* _itemImage_ -**base64Image**- The image of the item.
* _silentPurchase_ -**boolean**- Show purchase confirmation dialog or not.
* _developerPayload_ -**json**- (Optional) Data to store about the purchase.


*Requires declared capability "_coins_" during **gamee.Init**

**Complete Usage**

```javascript

gamee.purchaseItemWithCoins({coinsCost:50,itemName:'ball',
itemImage:dataURL, silentPurchase: true, developerPayload:"Good Item"},function(error,data){

    if(data && data.purchaseStatus){ // data.purchaseStatus indicates if the player bought the item or not
        console.log('item bought')
    }else{
        console.log('item not bought')
    }
    if(data.coinsLeft){ // data.coinsLeft indicates remaining amount of coins of player
        var coinsLeft = data.coinsLeft
    }
})
```
***
### <a name="purchaseItemWithGems"></a> gamee.purchaseItemWithGems
Function used to purchase items inside the game using GAMEE Gems.

**Parameters**

* _gemsCost_ -**number**- The cost of the item.
* _itemName_ -**string**- The name of the item.
* _itemImage_ -**base64Image**- The image of the item.
* _silentPurchase_ -**boolean**- Show purchase confirmation dialog or not.
* _developerPayload_ -**json**- (Optional) Data to store about the purchase.

*Requires declared capability "_gems_" during **gamee.Init**

**Complete Usage**

```javascript

gamee.purchaseItemWithGems({gemsCost:50,itemName:'ball',
itemImage:dataURL, silentPurchase: true, developerPayload:"Good Item"},function(error,data){

    if(data && data.purchaseStatus){ // data.purchaseStatus indicates if the player bought the item or not
        console.log('item bought')
    }else{
        console.log('item not bought')
    }
    if(data.gemsLeft){ // data.gemsLeft indicates remaining amount of gems of player
        var gemsLeft = data.gemsLeft
    }
})
```

***

### <a name="gameegameover-adv"></a>gamee.gameOver
In addition, gameOver can send data that could be used later to run the game in the replay mode or in the ghost mode. Same data are used for both modes, to reflex that it is possible to pass also saveState.
You can also add saveState to the function, so you may stop using **gamee.gameSave()** and just make one call to the server

**Parameters**

* _replayData_ -**json**- (Optional) Data to use on replay mode or ghost mode.
* _callback_ -**callback**- (Optional) Callback.
* _saveState_ -**string**- (Optional) Data to use in the game.
* _hideOverlay_ -**boolean**- (Optional) Not show gamee overlay.


**Usage with replayData**

```javascript
var replayData = {
    // your data here, can be stringified json for example
    data: JSON.stringify({"life":50,"level":10}),
    // optional property, useful for games with random levels, should contain seed
    variant: "0.58366025891155"
};

gamee.gameOver(replayData, function(error) {
    if(error !== null)
        throw error;
});
```

**Usage with saveState**

```javascript
var saveState = JSON.stringify({"score":1000})

gamee.gameOver(null, null, saveState)
```

**Usage with hideOverlay**

```javascript

gamee.gameOver(null, null, false, true)
```
***
### gamee.share
Function used to share a post on feed or battles, when another user opens a game from that post the developer will get the shared _initData_ during **gamee.gameInit()** .

**Parameters**

* _score_ -**number**- (Optional) The score of the Player.
* _text_ -**string**- The message for the post.
* _picture_ -**base64Image**- Image for the post. The image should be in format 4:3 (640x480px), 1:1 (640x640), or 3:4 (640x852). Maximum size is 150 kB.
* _destination_ -**string**- It can be 'feed' or 'battle', it will indicate whrere the post is going to be published.
* _initData_ -**json**- (Optional) Data saved it to use it on the post for other players.

*Requires declared capability "_share_" during **gamee.Init**

**Complete usage**

```javascript
gamee.share({score:1000, text:"Look my Score",picture:base64,
destination:"feed", initData:json},function(error,data){
    if(data && data.shareStatus){
        console.log("shared post successfully")
    }else{
        console.log("shared post failed")
    }
}

```

***

### <a name="gameeemitter-adv"></a>gamee.emitter
Some events like "start" comes with params. In addition this object emits also other events: "ghostHide" and "ghostShow".

**Complete usage**

```javascript
// Will be emitted when user will start game or restart it.
gamee.emitter.addEventListener("start", function(event) {
    ... // your code to start
    event.detail.opt_replay // if true, game must start as replay
    event.detail.opt_ghostMode // if true, game must start in ghostMode
                               // (unless replay is true)
    event.detail.opt_resetState // if true, game should toss its current saveState
    event.detail.replayData // contains the replayData of the player´s next friend
                            // to beat.

    event.detail.callback();
});

gamee.emitter.addEventListener("ghostHide", function(event) {
    ... // your code to hide anything related to ghost in game.

    event.detail.callback();
});

gamee.emitter.addEventListener("ghostShow", function(event) {
    ... // your code to show anything related to ghost in game again.

    event.detail.callback();
});
```
***

***
