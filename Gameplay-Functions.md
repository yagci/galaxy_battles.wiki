## startGame()
```javascript
function startGame() {
  createPlayer();

  dKey = localStorage.getItem('difficulty');
  sKey = localStorage.getItem('speed');

  spawn = setInterval(() => {
    spawnAsset(difSet[dKey][0])
  }, difSet[dKey][1]);
  move = setInterval(() => {
    moveAssets(spdSet[sKey][0])
  }, spdSet[sKey][1]);

  points = 0;
  lives = 3;
  $('#score')[0].innerHTML = points;
  $('#lives')[0].innerHTML = '<i class="fas fa-heart"></i>'.repeat(lives);
}
```

## stopGame()
## createPlayer()
## movePlayer()
## createAsset()
## spawnAsset()
## moveAssets()
## shootEnemy()
