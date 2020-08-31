## updateSettingForm()
> gets called on index.html (only works on pages that have the input elements)

> updates `form > input` to show correct settings selection

```javascript
function updateSettingForm() {
    for (var d in defaultSetting) {
      $('input[name='+d+'][value='+localStorage.getItem(d)+']')[0].checked = true;
    };
};
```

* iterates over `defaultSettings`
* uses keys to retrive values from `localStorage`
* selects dom input element by using `name` and the `value` of `localStorage`
* sets `checked` to `true`

## applySettings()
> gets called on all pages and by `resetSettings()`

> enables/disables background animations and music
```javascript
function applySettings() {
  // enable/disable background animations
  if (localStorage.getItem('bganimation') == 'on') {
    $('.bg-svg').addClass('animate__animated');
  } else {
    $('.bg-svg').removeClass('animate__animated');
  };

  // enable/disable background music
  if (localStorage.getItem('bgmusic') == 'on') {
    if (bgMusic.playing() == false) {
      bgMusic.play();
    }
  } else {
    bgMusic.stop();
  };
};
```
1. **checks if backgroud animation setting is on**
    * if `true` => add class `animate__animated` to dom elements with the class `bg-svg`
    * if `false` // `else` => remove class `animate__animated` to dom elements with the class `bg-svg`
    * `animate__animated` is a class of [animate.css](https://animate.style/) (check their docs for further info)

1. **checks if background music setting is on**
    * if `true` => check if background music is already playing
        * if `false` => apply method `play()` to `bgMusic`
    * if `false` // `else` (means: background setting is off) => apply method `stop()` to `bgMusic`
    * `bgMusic` is an [howler.js](https://howlerjs.com/) object and declared in `sounds.js` (check their docs for further info)

## resetSettings()
> gets called via onclick on index.html

> resets `localStorage` settings with values of `defaultSettings`

> updates `form > input` to show correct settings selection

```javascript
function resetSettings() {
  for (var d in defaultSetting) {
    localStorage.setItem(d, defaultSetting[d]);
    $('input[name='+d+'][value='+defaultSetting[d]+']')[0].checked = true;
  };
  applySettings();
};
```
* iterates over `defaultSettings`
* uses keys to write values to `localStorage`
* selects dom input element by using `name` and the `value` of `defaultSettings`
* sets `checked` to `true`
* calls `applySettings()` to update background animation and music settings

## anonymous event listener
> listens for changes in any dom element `input`

> takes `name` and `value` from changed `input` and saves to `localStorage`

> calls `applySettings()` to update settings

```javascript
$('input').change(function() {
  localStorage.setItem(this.name, this.value);
  applySettings();
});
```