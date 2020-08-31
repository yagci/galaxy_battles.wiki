## createHowl()
> gets called in sounds.js for sound effects and background music

> takes path to sound file and options object, returns Howl instance
```javascript
function createHowl(link, options) {
  var options = options || {};
  var loop = options.loop || false;
  var vol = options.volume || 0.5;

  return new Howl({
    src: link,
    loop: loop,
    volume: vol
  });
};
```
* to make arguments `loop` and `volume` optional, default values are set

## anonymous event listener
> if dom element with the class `btn` is clicked, play the sound `btnClick`

```javascript
$('.btn').click(function() {
  btnClick.play();
})
```