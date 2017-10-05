# Guerre (War) Card Game

To learn about the game itself and the rules check out this [article](https://en.wikipedia.org/wiki/War_(card_game)).

This purpose of this exercise is to practice translating mockups (ideas, drawings, visions) into HTML, learn cool CSS skills, and to gain experience componentizing and organizing front-end "components."

**UPDATE:**  I've pushed a possible solution to the branch (emphasis on the fact that it's not the only solution out there).  Check out the `part1Aaron` branch. **No peeking if you haven't done it yourself!**

## Directions

There are a few steps to making this project happen. I'll try to add some harder challenge problems along the way, but for now, we're going follow these steps:

#### 1. Set up your development environment as outlined in the project root's README file.
There are a handful of useful libraries and tools that will make your life easy.  Don't worry if you don't know what each of them do yet, we'll get to that later.

The last step of the README "starts" the development environment and the automated build pipeline.  This automated process watches for changes to HTML, SCSS, JS files, and re-compiles the necessary pieces (e.g. converting SCSS to CSS) while also refreshing your browser tab (sometimes it's delayed so be patient or manually refresh).


#### 2. Build the following mockup in HTML/CSS
Write necessary HTML and [SASS](http://sass-lang.com/)/CSS to create a browser version of the mockup below. This step sounds easy, but is the "meat" of this whole exercise (if it were a dinner).  In future steps, we'll be adding interactivity to our app but to start we will need to build a static page that looks like the mockup below.

![](https://raw.githubusercontent.com/aaronpanch/guerre/wikiResources/mockup.jpg)

[Full Size Image](https://raw.githubusercontent.com/aaronpanch/guerre/wikiResources/mockup.jpg)

*Here are a few guidelines and tips while building this page*

* You don't need to follow the mockup to a T; however, you must include all the elements on the page (they're needed for later!)
* One goal is to practice CSS, so use the wealth of the internet to help you out
* Another goal is to learn effective ways of organizing markup and CSS, so see if you can come up with a cool schema
* Please don't use any third-party libraries--the goal of this is to practice CSS! If you're having a lot of trouble you may use a grid framework but it's not necessary.
* It's highly encouraged to use [SASS](http://sass-lang.com/) and leverage the tools it provides.
* Do you best to employ [semantic markup](https://en.wikipedia.org/wiki/Semantic_HTML)
* The cross-hatched/shaded regions represent the backs of the playing cards. In the picture above they are the face down cards played during a _war_.
* You don't need to show the depth of the war stack. It can just look like one card face down. Consider showing the stack a challenge "fastball", as opposed to a "Sunday hop" (for baseball fans).
* The areas designated as "logo" should use the respective logos (there are two that are referred to: [`app/images/logo_dark.png`](https://raw.githubusercontent.com/aaronpanch/guerre/master/app/images/logo_dark.png) and [`app/images/logo_light.png`](https://raw.githubusercontent.com/aaronpanch/guerre/master/app/images/logo_light.png)
* Please re-create using CSS (i.e. not an image) the card faces.  You can use [unicode characters](https://en.wikipedia.org/wiki/Playing_cards_in_Unicode) for each of the playing card suits. (You can even get fancy and try a [non-french suit](https://en.wikipedia.org/wiki/Suit_(cards))!)
* Don't eat from the tree--there are some CSS playing cards out on the web--don't use em!
* The boxed item with the word "Draw" is a button (that will initiate a war round).
* For simplicity, just use the values for score, round, and playing card rank that are pictured in the mockup.  If you really want you can get fancy.
* Avoid using explicit heights and widths on HTML elements (this doesn't mean that you can't, only use if you need to)
* Feel free to use any browser technology available (a.k.a probably avoid IE)
* The page does **not** need to be responsive--plan for it to fit on a large widescreen display ~ 1440ish pixels
* Have fun with the design! Choose exciting colors, add some shadow, or use a non-stock font!
* This task does not need Javascript, so don't use it!
* For this step in the exercise you'll only need to be dealing with the HTML index page [`app/index.html`](https://github.com/aaronpanch/guerre/blob/master/app/index.html#L32) and the styles directory [`app/styles`](https://github.com/aaronpanch/guerre/tree/master/app/styles). In the HTML file, look for the element that says "Add markup here!".

*Some sites for inspiration and reference:*

- [Dribbble](https://dribbble.com/shots)
- [Flexbox Docs](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)