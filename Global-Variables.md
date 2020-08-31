## defaultSetting
> declared in `settings.js`

> contains default settings:
> * for gameplay: `difficulty` and `speed`
> * for ui: `bgmusic` and `bganimation`
```javascript
var defaultSetting = {
  difficulty: 'easy',
  speed: 'slow',
  bgmusic: 'on',
  bganimation: 'on'
};
```
* created as `key` `value` pairs so that it can be easily stored and retrieved from `localStorage`

## difSet
> declared in `settings.js`

> intended use: values of `defaultSetting` as `keys`

> so if `difficulty` is `easy` => `difSet[difficulty][0]` is `0.3`
```javascript
var difSet = {
  easy: [0.3, 2000],
  hard: [0.1, 1000]
};
```
## spdSet
> declared in `settings.js`

> intended use: values of `defaultSetting` as `keys`

> so if `speed` is `slow` => `spdSet[speed][0]` is `10`
```javascript
var spdSet = {
  slow: [10, 1000],
  fast: [20, 500]
}
```

## aType
> declared in `settings.js`

> intended use: inside `createAsset()` in `play.js`

```javascript
var aType = {
  gift: ['asset gift', 'svg/017-rocket-1.svg'],
  enemy: ['asset enemy', 'svg/003-monster.svg']
}
```
* `[0] asset gift/enemy` is the `class` given to the asset
* `[1] svg/[..].svg` is the path to the svg icon


## Others
> all declared in `play.js`

### points
> `int` to count game score

> init at 0

### lives
> int to count number of lives

> init at 3

### spawn
> declared as empty variable

> used to create named `setInterval` fuction for `spawnAsset()`

### move
> declared as empty variable

> used to create named `setInterval` fuction for `moveAsset()`