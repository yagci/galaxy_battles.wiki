## General Concept
The idea was to create a simple retro-ish browser game that allows user inputted settings (like difficulty and speed) to change the gameplay scenario.

## Limitations
### Set by course (relevant selected)
- Creation of an **interactive web presence** with several linked HTML pages on a freely selectable topic. (min. 3 pages/person)
- **Interaction with simple JavaScript**
- **Animations with CSS**
- **Documentation of the project**. The documentation should provide _information about the topic and the content, the benefits for the user, the technologies used, the concept for the page structure and the navigation_. **The code is explained in the script files through comments.**

### Set by myself
Initially, I planned to implement the game with a framework like Angular or vuejs. However, I wanted to test myself by only using javaScript (and jQuery) as well as a few libraries to create the game. This brings challenges of its own, but I have never before used the localStorage manually when creating a website/browser application, so I wanted to test myself.

## Game Concept
### Initial Concept in Planning
Inititally the plan was to create a simple **clicker game**, that spawns assets (dots or svg icons) and despawns them after a set amount of time. This would be fairly easy to implement, since the only user interaction would be the click. The gameplay would be like this:
1. element spawns into the svg viewbox
1. element moves around the viewbox
1. `user input` > `click`
    - if user clicks on element => despawn element, award points
1. if set amount of time passes without user clicking on element => despawn element, no points gained
1. game has either a timed end or game over after 3 missed elements

### Final Concept
After starting to look for inspiration on Codepen and other places (eg. vuejs or Angular Examples), I decided I wanted a game in which the user can actually move elements on the gameboard (svg viewbox). My personal preference for games are more like the initially planned clicker game, but I think for an implementation of interactive browser games the ability to have and move a player piece is more fun and engaging. It is also harder to code than just checking if the user has clicked the element.

After deciding on having a movable player piece, I thought of those classic 8bit arcade games. Those were monsters are attacking and the player can either kill or avoid them. It is a game concept that is well known and doesn't require a lot of time to understand. To make things more dynamic and interesting, I decided to add two types of elements (called `asset` in the code):
1. enemy (or monster)
1. gift

Since this idea was inspired by those arcade games, I instantly wanted to have a galaxy/space theme to go with it. I browsed SVG Icon libraries until I found a free pack that I liked and then I designed the rest of the UX based on that. By using Bootstrap and GoogleFonts, as well as Fontawesome, the design process becomes quite easy. Only a few customizations are needed (see `custom.css`)

All outside libraries are injected via a CDN (Content Delivery Network) to keep the folder structure as clean as possible. Only the required sound and svg files are added to the project folder (not the whole package they come with). As such we have a fairy simple file structure:

```
.
├── index.html
├── how-to.html
├── play.html
├── css/
│   ├── custom.css
├── js/
│   ├── settings.js
│   ├── custom.js
│   ├── sounds.js
│   └── play.js
├── sfx/
│   └── ...
├── static_html/
│   ├── background.html
│   ├── footer.html
│   └── game_title.html
├── svg/
│   └── ...
└── README.md
```
To make sure the folder structure is as clean and even as possible, there's a folder `css` even though there is only one file inside. This makes it easy to add more css files in the future or split them up into different files if the project should be improved upon. For that same reason is the function `getRandomInt()` the only function inside `custom.js`.

## Code
For information on the code, either check out **the relevant sections of the wiki** or the comments inside the files.

### [Global Variables](global-variables)
    contains variables declared outside of functions and their usage
### [Settings Functions](settings-functions)
    contains the functions declared inside `settings.js` and a short description of their usage
### [Custom Functions](custom-functions)
    contains the functions declared inside `custom.js` and a short description of their usage
### [Sound Functions](sound-functions)
    contains the functions declared inside `sounds.js` and a short description of their usage
### [Gameplay Functions](gameplay-functions)
    contains the functions declared inside `play.js` and a short description of their usage

## Enhancements

### What should have been incluced?
- Gun/Shooting/Laser svg
    > each time the player shoots, an icon/image/svg element should move from the player characters current position upwards

    > if an enemy is in reach => stop icon/image/svg from moving further and then play enemy hit sound

    > if no enemy is in reach => let the icon/image/svg reach the top of the viewbox and "fly out of view"
- Changes to spawn rate and movement the longer the game is running
    > basically just setTimeout => clearInterval(spawn/move), setInterval(spawn/move, new time)
- For more enhancements, check out **[Issues](https://github.com/yagci/galaxy_battles/issues)** with the label `enhancement`.

### What is missing?
- CSS Animations

    > I feel like css animations are underused. the elements on the page are moving a lot, but I would have liked to add more custom animations for objects.

