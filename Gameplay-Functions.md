## startGame()

> gets called on `play.html` inside a `setTimeout()`

> calls `createPlayer()` and starts running `spawnAsset()` and `moveAssets()` via `setInterval()`

> adds number of lives and current score to UI
```javascript
function startGame() {
  createPlayer();

  dKey = localStorage.getItem('difficulty');
  sKey = localStorage.getItem('speed');

  spawn = setInterval(function() {
    spawnAsset(difSet[dKey][0])
  }, difSet[dKey][1]);

  move = setInterval(function() {
    moveAssets(spdSet[sKey][0])
  }, spdSet[sKey][1]);

  points = 0;
  lives = 3;
  $('#score')[0].innerHTML = points;
  $('#lives')[0].innerHTML = '<i class="fas fa-heart"></i>'.repeat(lives);
}
```

## stopGame()

> runs when lives < 1

> stops `spawnAsset()` and `moveAssets()` via `clearInterval()`

> opens pop-up/modal that displays the final score and a button to play again/refresh the page

> refreshes page after 5 seconds anyway

```javascript
function stopGame() {
  clearInterval(spawn);
  clearInterval(move);

  $('#final-score')[0].innerHTML = points;
  $('#gave-over').modal('show');

  setTimeout(function() {
    window.location.reload();
  }, 5000);
}
```

## createPlayer()
> called in `startGame()`

> creates svg image element, sets attributes and appends to svg viewbox

> everything is static, except for `x` coordinate, which is a random number between 0-460

```javascript
function createPlayer(){
  var player = document.createElementNS('http://www.w3.org/2000/svg', 'image');
  player.setAttribute('width', '64px');
  player.setAttribute('x', getRandomInt(460));
  player.setAttribute('y', 180);
  player.setAttributeNS('http://www.w3.org/1999/xlink', 'href', 'svg/037-moon-rover.svg');
  player.setAttribute('class', 'player');
  player.setAttribute('id', 'player');

  var gameboard = $('#gameboard');
  gameboard.append(player);
};
```

## checkKey()
> runs when any key is pressed (`document.onkeydown`) in `play.html`

> if `spacebar` => calls `shootEnemy()`

> if `left / right arrow` => `calc` is set to `-10 / 10` and calls `moveplayer(calc)`
```javascript
function checkKey(e) {
  e = e || window.event;
  var calc = 0;

  if (e.keyCode == '32') {
    // space bar
    shootEnemy();
  } else {
    if (e.keyCode == '37') {
      // left arrow
      calc = -10;

    } else if (e.keyCode == '39') {
      // right arrow
      calc = 10;
    }
    moveplayer(calc);
  };
};
```

## movePlayer()
> is called by `checkKey()`

> moves player

```javascript
function moveplayer(calc){
  playerMove.play();

  var x = calc + parseInt(player.getAttribute('x'))

  if (x > 0 && x < 440) {
    player.setAttribute('x', x);
  };
};
```
* `calc` is either `10` or `-10`
* playes sound effect `playerMove`
* gets current x-coordinate of player and adds `calc` to it
* if new x-coordinate is within the viewbox => set the new coordinate

## createAsset()

> is called by `spawnAsset()` with parameter value = `gift` or `enemy`

> creates svg image element, sets attributes, returns element to parent function

> dynamic attributes: `id`, `x`, `class` and `path` to image

> `path` and `class` taken from `aType`

> `getRandomInt()` generates `x`

> `id` takes first letter of `gift` or `enemy` and adds timestamp to make a **unique id** (currently no function, but might be useful for later enhancements

```javascript
function createAsset(aKey) {
  var asset = document.createElementNS('http://www.w3.org/2000/svg', 'image');

  asset.setAttribute('width', '32px');
  asset.setAttribute('y', 0);
  var unique = aKey.substring(0,1) + Date.now().toString();
  asset.setAttribute('id', unique);
  asset.setAttribute('x', getRandomInt(460));
  asset.setAttribute('class', aType[aKey][0]);
  asset.setAttributeNS('http://www.w3.org/1999/xlink', 'href', aType[aKey][1]);

  return asset;
};
```

## spawnAsset()

> is called by `setInterval()` inside `startGame()`

> parameter `i` is used to determine the probability of spawning gifts vs. enemies

> creates `asset` by calling `createAsset()` and placing it on the `viewbox`

```javascript
function spawnAsset(i){
  if (Math.random() < i) {
    var aKey = 'gift';
  } else {
    var aKey = 'enemy';
  }

  var asset = createAsset(aKey);

  $('#gameboard').append(asset);
};
```
* `math.random()` generates a number between `0` and `1`
* `i` can only be `0.1` or `0.3` since the values are taken from `[difSet](../global-variables#difset)`
* if random number is smaller than `i` => `gift` gets spawned
* else => `enemy` gets spawned

## moveAssets()

> is called by `setInterval()` inside `startGame()`

> moves assets down the viewbox

> (!) steps inside function need to be broken into smaller functions
> (only last else is the moving, everything else needs to be called as functions)

```javascript
function moveAssets(speed){
  var assets = $('.asset');

  if (assets.length > 0) {
    for (var i = 0; i < assets.length; i++) {
      var y = assets[i].getAttribute('y');
      y = parseInt(y);

      if (y > 155) {
        var x = parseInt(assets[i].getAttribute('x'));
        var playerX = parseInt($('#player')[0].getAttribute('x'));

        if (x > playerX-50 && x < playerX+50) {
          assets[i].remove();
          if (assets[i].getAttribute('class') == 'asset gift') {
            catchGift.play();
            points += 10;
            $('#score')[0].innerHTML = points;
          } else {
            getHit.play();
            lives -= 1;
            $('#lives')[0].innerHTML = '<i class="fas fa-heart"></i>'.repeat(lives);

            if (lives <= 0) {
              gameOver.play();
              stopGame();
            }
          }
        } else {
          assets[i].remove();
        }

      } else {
        var ny = y + speed;
        assets[i].setAttribute('y', ny);
      }
    }
  };
};
```
* gets all dom elements with the class `asset`, only runs the rest of the function if at least one element exists
* iterates over each `asset` via for loop
  * gets `y` coordinate for current `asset`
  * checks if `asset` is above the height of `player` `(y > 155)`
    * if `false` => add `speed` (+10 or -10) to `y` and update y coordinate of `asset`
    * if `true` => get x coordinates of `asset` and `player` and check if they are within range of each other
      * if `false` => despawn `asset` by calling `remove()` on it
      * if `true` => also despawns `asset`, but checks if `asset` type is `gift`
        * if `true` (`gift`) => plays `catchGift` sound, adds 10 points to `score`, updates dom element
        * if `false` (`enemy`) => plays `getHit` sound, removes 1 from `lives`, updates dom element
          * if all `lives` are lost => plays `gameOver` sound, calls `stopGame()`

## shootEnemy()
> called in `checkKey()` when spacebar is pressed

> plays shooting sound effect, checks if enemy is above player (or within range)

> if enemy is hit => despawns enemy, plays explosion sound effect and awards points
```javascript
function shootEnemy(){
  // play sound effect
  // only shot not hit
  shootLaser.play();

  // get location of player (x)
  var x = parseInt(player.getAttribute('x'));

  // get range of location
  // spawn is random but movement is always ten pixel
  // so there needs to be a few pixel on each side that get counted too
  var min = x - 5;
  var max = x + 20;

  // get locations of assets (x)
  var assets = $('.asset');
  for (var i = 0; i < assets.length; i++) {
    if (assets[i].getAttribute('class') == 'asset enemy') {
      var assetX = parseInt(assets[i].getAttribute('x'));

      // check if asset in range of shot
      if (assetX > min && assetX < max) {
        assets[i].remove();
        enemyHit.play();
        points += 10;
        $('#score')[0].innerHTML = points;
      };
    };
  };
};

```
