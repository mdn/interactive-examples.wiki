## 5 July 2017

### Agenda

Release blockers:
* https://github.com/mdn/interactive-examples/issues/54
* https://github.com/mdn/interactive-examples/issues/55
* https://github.com/mdn/interactive-examples/issues/68

UX/visual design review?

Making CSS more obviously editable.

Detailed feedback from All-Hands:
* transitions for CSS editor?
* CSS looks like a series of rules
* Tooltip, or links to docs?
* JS: disable "Reset" unless needed?
* text overflow in output
* should avoid horizontal scrollbars

## 20 June 2017

### Feature detection/unsupported features

Decide on whether we want to include vendor prefixes in the CSS examples or stick to final implementations of the specification. This does not relate to which examples we will include but, relates to showing the live code editor based on CSS property support.

The current feature detection solution implemented for when we will show the live code editor is based on the following:
https://github.com/mdn/interactive-examples/blob/master/js/mce-utils.js#L9

Currently, if for example the browser does not have `tmpElem.style.transform` for example, we will fall back to static examples. This means that we are showing/hiding based on the overall CSS property, and not on a more granular basis.

* Is this sufficient?
* For some of the CSS properties we can use the same technique and be more granular but, it is not a one size fits all. Should we call this good enough for the first release, and research more on this for a future update?

> 3. if some but not all syntax variants displayed are supported by the current browser, use the live editor but display a note saying that not all examples may work properly in the current browser.

The non-granular aspect described above, means that we will not be able to support point 3 above. It was marked as optional so, I guess we just need to make a call.

#### Conclusion

For the first release we will show the live editor if the main CSS property being demonstrated is supported. If it is not, we will fallback to static code examples.

Do we want to exclude certain versions of browsers completely from the live editor and just fallback to static examples by default?

#### Conclusion

Feature detection should already take care of this.

### Sample pages

Here are two example pages that I have put up on MDN for review and testing:
CSS: https://developer.mozilla.org/en-US/docs/User:schalkneethling:transform
JS: https://developer.mozilla.org/en-US/docs/User:schalkneethling:push

#### Action items

Stephanie and Will to play around with the demo pages and provide feedback via Github issues.

### Move this meeting?

#### Conclusion

Yup, let's do it.

### Workshop/demo in SF?

#### Conclusion

Most definitely. Will to schedule a time etc. This might be useful in this regard:
https://public.etherpad-mozilla.org/p/June_All-Hands_-_Dev_Teams

## 13 June 2017

### Conditionally show live examples based on feature detection
https://github.com/mdn/interactive-examples/issues/33

Should we include a custom build of https://modernizr.com/download?setclasses or should we roll our own that we build up over time as we need extra checks?

#### Conclusion

Let's not use modernizr. It's too big, and since we'd need a customised version for each page, we wouldn't get a lot of reuse. Instead we should do feature detection ourselves, making the code to do feature detection part of the contribution workflow for pages.

For UX here, the proposal is:

1. if no syntax variants displayed are supported by the current browser, then show a static page
2. if all syntax variants displayed are supported by the current browser, use the live editor
3. if some but not all syntax variants displayed are supported by the current browser, use the live editor but display a note saying that not all examples may work properly in the current browser.

(3) is optional, depending on how difficult it is. Schalk will investigate this and make a recommendation.

### Typing "while(1){}" then clicking "Run" hangs the browser
https://github.com/mdn/interactive-examples/issues/50

I am thinking one of three things:

1. To really know if the code is dodgy we probably need to run the code through a parser or linter
2. If run through a linter, it would ignore style things and only flag true error cases, like infinite for loops
3. We are really protecting the user from themselves here so, keep as is i.e. if they enter code that will cause an infinite loop, it will only affect them, no other user. Side note: I am able to crash jsFiddle using a common infinite while loop or for, for that matter ;p
4. This seems more serious to me, we are using eval. I am kinda uncomfortable with it so I am thinking:
4.1 Is there a way to use CodeMirror to execute the function safely
4.2 We find a way to not use eval but instead use .call or something safer

#### Conclusion

jsfiddle does not protect against infinite loops, codepen does. We should look into protecting against this, but it's not a blocker.

Using a heuristic (like killing the script after a few seconds) is probably more robust than a linter.

Schalk will talk to Piotr (jsfiddle author) to get his opinion.

As for eval: we have some protection due to running in an iframe. We should consider using the sandbox attribute. Code Mirror won't help us here.

### Planning session at the SF All-Hands?

#### Conclusion

Yes!