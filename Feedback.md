Collected feedback from various people as they test the UI/UX and functionality of the interactive editors.

## Chris Mills

Regarding the JS editor

> I had a fiddle with this, and it works nicely, although there is a lot of scope for people to start doing weird things with the demo, like this for example:

```
// create an array
var exampleArray = ['pigs', 'goats', 'sheep']

// add one or more elements
exampleArray.push('cows', 'horse');

// log the result
var test = document.createElement('p');
test.textContent = exampleArray;
document.body.appendChild(test);
console.log(exampleArray);
```

> or

```
// create an array
var exampleArray = ['pigs', 'goats', 'sheep']

// add one or more elements
exampleArray.push('cows');
alert(exampleArray);
```

> The latter isn’t so bad but the former starts to break the UI. It makes me wonder if there is a need to educate people on how to use it/what outputs are good to use (e.g. some kind of popup information panel?), or a way to stop people doing certain silly things? I mean, it seems logical to me, but people do all sorts of weird things when left to their own devices.

## Schalk Neethling

Indeed, we do not guard the user against themselves here. We have for example also thought about things like:

```
while (true) {
   // do stuff
}
```

Doing this or the `for(;;) {}` will lock up the user's browser and eventually crash it. jsFiddle also does not prevent people from doing this whereas Codepen.io does. Reached out to Chris from Codepen and they solve the problem[[https://github.com/CodePen/InfiniteLoopBuster](https://github.com/CodePen/InfiniteLoopBuster)] basically by parsing out the JS and checking for problems such as infinite loops etc.

For this that is most likely overkill, and instead some user education will help.

## William Bamberg

This is similar to this bug https://github.com/mdn/interactive-examples/issues/50 which we decided not to fix, at least in the first version. If we did want to fix it, I can think of a couple of possible options:

* the editor could eval the code in a worker and get the result back by message-passing. Code in the worker wouldn't get access to the document.
* more radically, the whole editor UI, including the output box, could live in Kuma, and just use the iframe to eval the code, and get the result back by message passing

> Also, when you’ve broken the UI, the reset button doesn’t fix it again? Should the reset button reload the iframe, rather than just resetting the UI, to get rid of any weird stuff the user may have done to it?

## Schalk Neethling

Perhaps or, alternatively we could add a reload editor button? So, should the user have messed things up unintentionally, they have that option available.

## Chris Mills

Regarding the CSS editor

> Some observations(transform example specifically):

> * The rotate 3D option doesn’t seem to animate

## William Bamberg

We should just remove this option.

### Schalk Neethling

Done - https://github.com/mdn/interactive-examples/pull/140

> * The iframe needs to be taller, to get rid of the scrollbar 

## William Bamberg

Yes, we need to review sizes of things. This is somewhat tied to the article page redesign though.

> * When you change a value and then press reset, the resetted text value jumps across to the left slightly (see attached screenshot)

![](https://d26dzxoao6i3hh.cloudfront.net/items/2u1J2V1X0r2X02213F32/unnamed.png?v=651a667c)

## Schalk Neethling

This has been resolved in https://github.com/mdn/interactive-examples/commit/a4e549a317ad7c3876a6fc7c0bf7a74e8593e66d

> Additional observations:

> * When the code lines are really long, they run off the right hand edge of the pre blocks. Could you fix this using something like white-space: pre-wrap ?
> * As a related issue, when you start to edit longer code lines the reset button appears over the top of the example, making it hard to see some of the line you are editing.

## William Bamberg

I've filed https://github.com/mdn/interactive-examples/issues/135 for this.

> * To save the problem of the code example being really tall on the page (as with the transform example), could you have the list of examples to choose from set at a fixed height and have it scrolling to make them all accessible?

## William Bamberg

I want all the options to be visible without any scrolling.

> * It seems weird the arrow that marks the currently selected code snippet being on the right hand side of the block and not pointing at it. I guess the point is that it’s pointing at the resulting output. Do we need it at all? Could we not just reduce the opacity on all the block slightly, and have the selected one at full opacity, or something?

## William Bamberg

It sounds from this and some of your other comments that you are getting the top/bottom layout, where the code choices sit above the output. We hope that after the article page redesign, for most browser widths people will get the side/side layout, which is IMO much better: http://imgur.com/a/X2LQ2.

I agree that we should hide the arrow for the top/bottom layout: https://github.com/mdn/interactive-examples/issues/137.

> * The background-image examples don’t make much sense. I’m assuming they’re not finished?
> * The border image examples with linear gradients are quite hard to understand. Makes me wonder if more explanation is needed, or if they need to be simplified.

## William Bamberg

As I said, we need more work on the actual content, we're mostly concentrating on the editor at the moment.

## Suggested UI updates to CSS editor from The Brigade

![](https://s3.invisionapp-cdn.com/storage.invisionapp.com/boards/files/167568408.png?x-amz-meta-iv=1&x-amz-meta-ck=bdaac15f05e8295416348163c1c7ec4d&AWSAccessKeyId=AKIAJFUMDU3L6GTLUDYA&Expires=1504224000&Signature=LIx056upfPU%2B2tcifsUD82NYEZQ%3D)

## Schalk Neethling

In general this looks pretty good. The small blocks causing the code to wrap to multiple lines is probably not ideal.

I am also wondering, this is only for one specific view of the editor. We do not always have as much horizontal space so, how would this play out if the layout is stacked with the code at the top and the output at the bottom?