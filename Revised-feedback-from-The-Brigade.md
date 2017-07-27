The inVision version is located here:
https://thebrigade.invisionapp.com/boards/FY3B4IYVEWGPZ/

# CSS Editor

## Vertical layout

![](https://d26dzxoao6i3hh.cloudfront.net/items/1x3S0402080H1g1i3J2C/Screen%20Shot%202017-07-27%20at%2010.05.52.png?v=eb244864)

## Horizontal layout

![](https://d26dzxoao6i3hh.cloudfront.net/items/1P2b0m0Q2A2R0Q2Y331B/Screen%20Shot%202017-07-27%20at%2010.06.41.png?v=22e5af1f)

## Suggested colour palette

![](https://d26dzxoao6i3hh.cloudfront.net/items/0f0m0c3M162s1m2C1e33/Screen%20Shot%202017-07-27%20at%2010.20.54.png?v=1c7e3dc2)

* Container: `background-color: #fff;` `border: 1px solid #eaf2f4;`
* Left pane: `background-color: #f5f9fa;` `border: 1px solid #eaf2f4;`
* Blue side border: `border-left: 10px solid #3f87a6;`
* Black side border: `border-left: 10px solid #000;`
* Generic border style: `border: 2px solid #000;`
* Gray hue: `background-color: #919191;`

## Feedback

### William Bamberg

* I like the arrow much better than the border-left
* I understand why they fade the non-selected options so much, but I think it's important that all options are readable if this is to work as a replacement for the existing static syntax examples
* I much prefer the code to live in one line and not wrap. This means we should give it as much horizontal space as we can, as well as choose syntaxes that are short enough to fit.

### Eric Shepherd

* I agree with Will that we need to always prioritize making sure the code doesn't unnecessarily wrap. We may need a way to control whether the horizontal layout is even used, in cases where the writer knows the code is wide. I have three ideas on this:
  * First, we could let the writer specify in the macro that embeds the sample that the code is wide and the layout needs adjusting.
  * Second, we could use an intelligent bit of JS to look at the width of the code and make that decision automatically.
  * Third, and possibly most interestingly, we could reduce the scale of the box into which the results are rendered so that it takes up less space, allowing a click to open it full-scale in the vertical layout, or in a lightbox, or in some other way. This could be really helpful in many cases, including both the "wide code" and mobile scenarios.
* Finding a way to highlight the current sample is important but Will's right that fading them like they currently show is making them hard to read. This is still documentation, so they need to be legible. What about putting a little brighter color border around the active box than the muted blue currently in use? Or using the triangle or another indicator to point at the active one, as shown (sort of) in one of the mockups.

### shobson

* I would prefer not to have a scroll bar. That's not always possible though so I like the scroll bar on the left. (Not sure it's technically possible but worth a try.)
* I don't like the thick border on the left.
* I agree the faded ones are too faded.
* I think the border next to the faded ones should also be faded, not higher contrast.
* The side by side gives the output too much space at the expense of the code, which is the important part.
* We should use `#333` instead of `#000` to match kuma.
* The CSS does not have or need a run button (and why is it in the horizontal one and not the vertical one ?!?)
* We should still remove the arrow from the vertical layout.
* By moving the "Try editing the selected example, or select a different example:" text out of the iframe we could style it and translate it using kuma or kumascript \o/ However, I think it takes up too much space as they have proposed. I'm still not 100% happy with the wording either. (View the invisionapp mockups to see it)

## JS Editor

## Vertical layout

![](https://d26dzxoao6i3hh.cloudfront.net/items/0j3o1W1h1D3B300V2h3q/Screen%20Shot%202017-07-27%20at%2010.06.21.png?v=d00149ba)

## Horizontal layout

![](https://d26dzxoao6i3hh.cloudfront.net/items/3u3C2P3d3O462x0x0v0U/Screen%20Shot%202017-07-27%20at%2010.06.57.png?v=7962c918)

## Suggested colour palette

![](https://d26dzxoao6i3hh.cloudfront.net/items/1i2c0I2d1T1h031d3J0W/Screen%20Shot%202017-07-27%20at%2010.30.29.png?v=d601b452)

* Container: `background-color: #fff;` `border: 1px solid #eaf2f4;`
* Left pane: `background-color: #f5f9fa;` `border: 1px solid #eaf2f4;`
* Blue side border: `border-left: 10px solid #3f87a6;`
* Black side border: `border-left: 10px solid #000;`
* Generic border style: `border: 2px solid #000;`
* Gray hue: `background-color: #919191;`

### Eric Shepherd

* I assume the Reset button not being included in the vertical layout is just an omission from the mockup and not a design decision?

### shobson

* It does not make sense to move the JS to a side-by-side display on larger screens, we should just use the vertical layout all the time.
* I like that the border matches the border of the currently selected CSS example.

## Overall suggestions by The Brigade

* Made the placement and styling of buttons consistent between the two editors (This is a UI/UX suggestion) 
* Made the background colors consistent between the two editors
* Suggested a hover state for active block of code
* Suggested text wrapping within a block of code
* Suggested colors for inactive and selected blocks of code

### Eric Shepherd

* If possible, we should try to make the wrapping of code somewhat appealing; traditionally, the second and subsequent lines of wrapped code are indented (ideally a visibly different amount than a usual single tab).