## getRandomInt()
> gets called in `createPlayer()` and `createAsset()` in play.js

> takes number `max` and returns a random number between 0 and `max`
```javascript
function getRandomInt(max) {
  return Math.floor(Math.random() * Math.floor(max));
}

```