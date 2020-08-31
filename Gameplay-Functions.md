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
## createAsset()
## spawnAsset()
## moveAssets()
## shootEnemy()
