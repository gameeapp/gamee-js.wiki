Gamee framework provides also other functionalities that might be helpful. Using them is optional. 

* [gamee.gameInit](#gameegameinit-adv)
* [gamee.updateScore](#gameeupdatescore-adv)
* [gamee.gameLoadingProgress](#gameegameloadingprogress)
* [gamee.gameSave](#gameegamesave)
* [gamee.requestSocial](#gameerequestsocial)
* [gamee.requestPlayer](#gameerequestplayer)
* [gamee.requestPlayerReplay](#gameerequestplayerreplay)
* [gamee.requestPlayerSaveState](#gameerequestplayersavestate)
* [gamee.purchaseItem](#gameepurchaseitem)
* [gamee.logEvent](#gameelogevent)
* [gamee.loadRewardedVideo](#gameeloadrewardedvideo)
* [gamee.share](#gameeshare)
* [gamee.gameOver](#gameegameover-adv)
* [gamee.emitter](#gameeemitter-adv)

***

### <a name="gameegameinit-adv"></a>gamee.gameInit
In advance gameInit might pass gameCapabilities array which might contain "saveState", "replay", "ghostMode","socialData","playerData","share","logEvents","rewardedAds" and "coins". 

**Passing capabilities example**
    
```javascript
var capabilities = ["saveState", "replay", "ghostMode", "socialData","playerData","share",
"logEvents","rewardedAds","coins"];

// signature: controller, controllerOptions, gameCapabilities, callback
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
    var locale = data.locale; // contains the country and the language of the player
    var gameContext = data.gameContext; // contains the context of the game it could be "normal" or "battle"
    var initData = data.initData; // json received if a player access the game through a post made with 
                                  // the "gamee.share" function


... // your code that should make game ready
});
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

### gamee.gameLoadingProgress
This currently works only with Facebook. Report the progress of initial resource loading. Using this method on other platform then Facebook does nothing. 

**Complete usage**

```javascript
gamee.gameLoadingProgress(50); // Assets are 50% loaded
```

***

### gamee.gameSave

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

### gamee.requestSocial 
Will get more social data about Gamee players. 

**Complete usage**

```javascript
gamee.requestSocial(function (error, data) {
    if (data && data.socialData && data.socialData.friends) {
        data.socialData.friends.forEach(function (friend) {
            console.log(friend);
            // { name : "playerName", avatar : "url?", highScore: 1000 }
        }
    }

    if (data && data.socialData && data.socialData.player) {
        console.log(data.socialData.player)
        // {name:"playerName", highScore:1000, avatar:url, userID: 123456, coins:1000}
    }
});
```

***

### gamee.requestPlayer
Will get information about the player only. 

**Complete usage**

```javascript
gamee.requestPlayer(function (error, data) {

    if (data && data.player) {
        console.log(data.player)
        // {name:"playerName", highScore:1000, avatar:url, userID: 123456, coins:1000}
    }
});
```

***

### gamee.requestPlayerReplay
Will get information for Replay Mode, you need to add the "userID" for the player you want to get the replay data. 

**Complete usage**

```javascript
gamee.requestPlayerReplay(usedID,function (error, data) {

    if (data && data.replayData) {
        var replayData = data.replayData
        // developer should use this data according to the game
    }
});
```

***

### gamee.requestPlayerSaveState
Will get information for Save State, you need to add the "userID" for the player you want to get the save state data. 

**Complete usage**

```javascript
gamee.requestPlayerSaveState(usedID,function (error, data) {

    if (data && data.replayData) {
        var replayData = data.saveState
        // developer should use this data according to the game
    }
});
```

***

### gamee.logEvent
Events that the developer can store so he would be able to see statistics of the game. 

**Complete usage**

```javascript
gamee.logEvent("eventName","eventValue");
// "eventName" value should be string.
// "eventValue" shouldn´t be longer than 24 characters.
```

***

### gamee.loadRewardedVideo
Function used to show video ads inside the games. 

**Complete usage**

```javascript
var isVideoReady = false
gamee.loadRewardedVideo(function(error,data){
    if(data && data.videoLoaded){
        isVideoReady = true // video loaded
    }else{
        isVideoReady = false // video not loaded
    }
})

if(isVideoReady){
    gamee.showRewardedVideo(function(error,data){
	if(data && data.videoPlayed){
            //video played
	}else{
	   //video not played
	}
    })
}

```

***
### gamee.purchaseItem
Function used to buy and sell items inside the game with the Gamee Coins. 

**Complete usage**

```javascript
function toDataURL(src, callback) {
        
    var image = new Image();
    image.crossOrigin = 'Anonymous';

    image.onload = function() {
        var canvas = document.createElement('canvas');
        var context = canvas.getContext('2d');
        canvas.height = this.naturalHeight;
        canvas.width = this.naturalWidth;
        context.drawImage(this, 0, 0);
        var dataURL = canvas.toDataURL('image/png');
        callback(dataURL);
    };

    image.src = src;
}
// function used to get a base64 image with the source of a local image.

toDataURL("images/localImage.png", function(dataURL) {

    gamee.purchaseItem({coinsCost:50,itemName:'ball',
    itemImage:dataURL, developerPayload:"Good Item"},function(error,data){
                    
        if(data && data.purchaseStatus){
            console.log('item bought')
        }else{
            console.log('item not bought')
        }
        // data.purchaseStatus indicates if the player bought the item or not
        if(data.coinsLeft){
            var coinsLeft = data.coinsLeft
        }
        // data.coinsLeft indicates the coins left that the player has
    })
    // coinsCost is the cost of the item
    // itemName is the name of the item shown on the dialog
    // itemImage is the base64 image
    // developerPayLoad is an optional json structure to save with purchase
});

```

***

### <a name="gameegameover-adv"></a>gamee.gameOver
In addition, gameOver can send data that could be used later to run the game in the replay mode or in the ghost mode. Same data are used for both modes. 

**Complete usage**

```javascript
var replayData = {
    // your data here, can be stringified json for example
    data: JSON.stringify({"life":50,"level":10}),
    // optional property, useful for games with random levels, should contain seed
    variant: "0.58366025891155"
};

var saveState = JSON.stringify({"score":1000})
// you can add saveState feature also to the gamee.gameOver() function
// so you may stop using gamee.gameSave() and just make one call to the server
gamee.gameOver(replayData, function(error) {
    if(error !== null)
        throw error;
},saveState);
```

***
### gamee.share
Function used to share a post on feed or battles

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
// text - string it would be shown on the post as a message
// picture - base64 image that will appear on the post
// destination - string it could be either "feed" or "battle" 
// initData - json data that should be used if another player access a game through that post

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