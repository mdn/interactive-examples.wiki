## 5 February 2019

### CodePen embeds

Last sprint Schalk delivered CodePen embeds on MDN -> work great.

There are concerns about security (loading third party libraries) and about having the code on all pages.
* security: assessment is ongoing.
* having the code on all pages: unlikely to have a big impact on performance, and having it only on some pages is much harder to implement.

We will not be having user testing of this feature in the next sprint, so the decision is: remove the CodePen integration for now, and add it back when we are ready for user testing.

### interactive examples on mobile

It's been requested that we stop showing interactive examples on mobile: https://bugzilla.mozilla.org/show_bug.cgi?id=1522937 due to performance concerns, and Schalk will work on this in the next sprint.

This is difficult to do in a way that actually helps with performance. Decision: in the next sprint write two different versions of a page:

* one that sets to iframe is display:none
* one that removes the macro from the page

Compare the performance of these with the current performance, and decide what to do next.

## 8 January 2019

### Work for the next sprint:

* Will: write up overall plan for integrating CodePen embeds:
  * proposed UX
  * changes needed in Kuma
  * possible changes needed in KumaScript
  * changes needed in the way interactive examples are built and delivered
  * identify main milestones

* Schalk (subject to availability): start work on the Kuma changes needed to integrate CodePen embed. Will and Schalk will draft a user story for this over the next couple of days.

### Open questions

* inlining interactive examples. Who is working on it and who is leading the project? Are we going ahead with it? What is its priority compared with other work? It has implications for the way we build and deliver JS, CSS, HTML interactive examples. It seems likely that this will overlap with the way we plan to do this for Web API examples and CodePen, but we're missing a plan and overall design for this work.

## 27 November 2018

Schalk spent last sprint investigating if there are likely be any big technical problems with embedding CodePens on MDN: https://github.com/mdn/interactive-examples/issues/1228. The outcome seems to be: not as far as he can tell.

CodePen have a demo to show us! They asked if we want to schedule a video call to walk through it. We do, but we would also like to get our hands on the demo so we can try it out. Next week is a bad time for a call with them though. Let's ask if they can do it this week, and if not we could try during the All-Hands or even the week after. Or if all that fails Schalk could talk to them of course.

One concern about the feature as proposed:

> you can wrap code blocks you already have in \<pre>\<code> tags in a \<div> that will progressively enhance them up to Embeds that will render the code and all that. You'll have a lot of control over the size, style, code you're passing in, etc. 


We would probably like to have a model where just the JS is visible on page load, with a button that turns it into an embed. 2 reasons:

* possibly better UX that way: simpler for people who don't care to interact with the example
* probably better performance to defer the CodePen stuff until someone actually asks for it, than to ask everyone to pay the cost whether they want it or not.

It would probably be quite easy for them to add this. So let's see what the demo is like and ask for changes if we think we need them. That's what demos are for.

Sprint planning: we can move ahead with a plan to get the interactive example source into the Wiki pages. Current proposal is to publish it as an npm package, and it seems like a good idea to follow the BCD structure for addressing things. It would also be good for the source to be "CodePen agnostic" - i.e. without any CodePen-specific CSS classes or anything like that, so others could access the examples too.

Will to:
* email Chris to suggest possible times to call
* file a user story/issue for npm packaging -> https://github.com/mdn/interactive-examples/issues/1244

## 9 October 2018

### Current status

Current status: about to merge Web API editor branch. Will will do some testing today, then Schalk should be able to merge it the next day if it looks good. No reason to expect it won't look good.

Currently the example has to explicitly get the shadow DOM root. This is a blocker probably even for user testing. Schalk is investigating a fix.

### Using a third party editor?

Discussed using a different implementation for the editor (e.g. Codepen/Dabblet). The motivation for this is the concern that we will spend too much time maintaining the interactive examples editor, especially for the Web API version, when a similar implementation already exists.

Schalk: embedding a third-party editor will probably hurt performance. Conclusion: Schalk will do some quick (timeboxed to 1 day) performance testing comparing: (1) embedding our implementation and (2) embedding Codepen. If Codepen is much slower we will stop having this conversation for the time being at least.

It's not clear how this will interact with the plan to inline the editor.

Other concerns with using a third-party editor are (1) does it have to be open source? and (2) how can we keep the same (or a similar) contribution model?

### Complexity concerns for the WebAPI editor

Will: the WebAPI editor UI is big and complex, much more so than the other editors. It's a real concern that this will not be a good experience at the tops of the pages. Could we just show the code, then expand into the editor with a button? Obvisouly this is a lot easier with an inline editor than using an iframe. Let's consider this in user testing.

### User testing

Will will bring this up with Shili today.


## 7 August 2018

### Agenda

Schalk focus areas for next sprint

* [Continued] CSS Examples: Handle scenario where one property value is not supported - I created a proposal for another possible option for how to handle this, see my comment here https://app.zenhub.com/workspace/o/mdn/interactive-examples/issues/441#issuecomment-409528534
* Exploratory work on Web API editor

## 26 June 2018

### Agenda

* HTML pages status
    * we deployed to MDN all the HTML examples that have been written
    * there are a few stragglers: 7 elements, and max 24 attributes. We should finish these.
    * the [font-face bug](https://github.com/mdn/interactive-examples/issues/887) is outstanding, as is the [linking bug](https://github.com/mdn/interactive-examples/issues/946).
    * I would like to discuss this comment: https://github.com/mdn/interactive-examples/pull/800#issuecomment-399287984

* Web API examples status
    * Will has drafted a proposal and sent it out for feedback: https://docs.google.com/document/d/1rHSMMyM4RSFjttXvWLwaqWDQiVzPlAQRqnchhLfp0tg/edit#

* CSS examples: handling unsupported properties
    * Will has drafted a thing for Schalk to look at

#### Sprint planning

* possible content items:
    * finish the HTML examples (~10 days)
    * write the JS String examples that were missed (~5 days)
    * we're probably not ready to write any Web API ones

* possible dev items:
    * fix outstanding HTML item issues
    * start thinking about prototype Web API editor
    * start thinking about handling unsupported CSS properties

### Minutes

#### Background images (https://github.com/mdn/interactive-examples/pull/800#issuecomment-399287984)

* we should have a build step to squash images: https://github.com/mdn/interactive-examples/issues/995
* we discussed three issues:
    1. it's confusing when the HTML implies that interaction  (e.g. selecting a pet) will cause the image to change
    2. the images are distracting in themselves: https://github.com/mdn/interactive-examples/issues/996
    3. the attribution footers are distracting and add cruft: if we want to use unsplash, we should attribute. We should consider using just CC0/public domain with no expectation of attribution: https://github.com/mdn/interactive-examples/issues/997

#### Next sprint

* for content, JS and HTML examples are both good candidates. Will will write user stories for these.
* for dev, possibly exploration of the CSS editor and Web API editor work are good candidates. Schalk and Will will write user stories for these. We're not sure yet which other priorities Schalk has for the next sprint.

## 8 May 2018

### Minutes

Schalk's made a lot of progress with https://github.com/mdn/interactive-examples/issues/706. We're now using Shadow DOM for Chrome and it's working effectively to isolate the effects of the CSS in the examples. Firefox (and Edge) don't support Shadow DOM, so the plan is to use the [ShadyCSS polyfill](https://github.com/webcomponents/shadycss) here. However, this isn't working. Schalk is trying to get help. If this approach isn't successful, he'll investigate parsing the CSS (possibly using [css-tree](https://www.npmjs.com/package/css-tree)). If that approach isn't promising we can probably live with this issue in Firefox and Edge. Firefox intends to add support for Shadow DOM in 63 (release date [mid-October](https://wiki.mozilla.org/Release_Management/Calendar#Future_branch_dates)). Alternatively we could use a worker and create a document there, then add it in an iframe. But this would add a lot of moving parts to the editor and we would very much like to avoid it.

Continuing to work on this issue will be one of Schalk's things for the next sprint.

The [`.output` selector doesn't work any more with Shadow DOM](https://github.com/mdn/interactive-examples/issues/881). We agreed that it would be best just to reinstate it, rather than make example authors include it in the example markup. The fix should be simple.

HTML examples work is progressing although we won't be done by the end of the sprint. Currently we're at about 50 examples left including the attributes. Will will continue to work on this with whatever time is available in the next sprint after any other things.

## 17 April 2018

### Minutes

https://github.com/mdn/interactive-examples/issues/706. This is a blocker for deployment of HTML examples (but not for writing them). The issue with links is fairly easy to fix, the issue with CSS less so. Schalk: we could use Shadow DOM to contain the CSS to the output. However, browser support is not there yet. Conclusion: researching a fix for this should be an item in the next sprint.

We have written a few HTML interactive examples, so have a bit of experience of what it's like to write them and what works. Let's plan to write some more in the next sprint. Let's write a Discourse post and file some GH issues, as we did for CSS. We could also make HTML examples a sprint goal for the team.

Also discussed the issue about CSS properties that aren't well supported. It's still on Will to write up some proposal for how we could handle this. We still need to do this, but it is a lower priority than getting HTML examples written.

## 6 March 2018

### Agenda

* Discuss outcome of HTML interactive editor user testing and next steps

### Minutes

Discussed the [results doc](https://docs.google.com/document/d/16Mh8wE4-MkmuLODnauYRoZJJfXQzIyQIIGxtKBuHXrE/edit?ts=5a9e5de8). What changes do we want to make to the HTML editor, based on the tests?
* Make the output section more obvious: add a legend, maybe some styling (border, box-shadow?).
* Be careful writing the content, to make it clear what the output is and how to interact with it.
* We can use explanatory text in the output window, as we already do for CSS, but be careful not to lean on it too much, because it's not localizable.
* Enable users to switch auto-update off? Not for the first version, but monitor feedback to see if enough people dislike auto-update.

Next steps:
* Q2 planning: let's plan to go ahead with the HTML editor in Q2.
* Schalk: take the next sprint to solidify the editor, before we add any new features to it. Once this is done we can update the HTML editor with the changes from user testing.
* Kadir: ask Julia for UX review, especially around the findings from user tests.
* Will: plan content for HTML examples. We're not actually blocked on this. However there probably won't be time to do this in the next sprint, because Paris. But let's discuss in Paris.
* When we are ready to put it into production, include a feedback mechanism.

In Paris:
* Schedule discussion of HTML example writing planning 
* Schedule discussion of Web API work

### Actions

* Will: write US for planning HTML content work
* Schalk: write US for solidifying editors
* Kadir: ask Julia for UX review
* Will: schedule discussions for Paris
* Will: publish outcomes doc to Discourse

## 13 February 2018

### Agenda

* Standardise colour palette used in interactive examples to match https://schalkneethling.github.io/mdn-fiori/patterns/variables/#colours
* HTML editor status and next steps
* Code reviews
* CSS examples: what's left?
* Improving the way we handle non-support for CSS examples
* Style guidelines for CSS (and more?)
* Should we use CodePen for HTML examples?
* Intent to decouple the builder from the examples repo.
  * It is getting more and more complex and *really* needs tests
  * I feel it would be best for it to live in its own repo, with its own set of tests
  * Published as an `npm` module and then used inside the interactive-examples repo
  * Possible names `mdn-examples-maker`, `example-o-rama`, `bob`, `mdn-wed-docs-examples-builder`, `mdn-examples-builder`, `cookie-cutter`
  * Any objections?

### Minutes

* **Standardise colour palette**: yes, let's do it!
* **HTML editor**: PR is open. We need to get it merged before we can do user testing. We should be in good shape to do user testing in the next sprint. Need to write a screener this week to start recruiting people. Should we block merging on a proper code review? We can ask Stephanie, Jon Petto and Alex Gibson, but they have other things to do. Let's ask them, and Will will have a look and see if it seems risky to merge without a review, just in case they can't get to it in time. Let's aim to merge this week or next week, so we can user test in the upcoming sprint.
* **Code reviews**: getting dev review for Schalk is going to be an ongoing issue.
* **CSS examples**: Will is going to assess where we are and how much is left.
* **Improving the way we handle non-support for CSS examples**: Will will email a strawman to Schalk about how we might do this.
* **Style guidelines for CSS (and more?)**: Schalk is working on a set of guidelines for this. We should make sure our contributors know about it.
* **Should we use CodePen for HTML examples?** The CSS examples are special, but the HTML examples are quite a lot like embedded CodePens. Should we consider using this instead of building our own? Reasons against: it's not open source, and the contribution model would change to...we're not sure. Reasons for: we would not have the burden of continuing to develop and maintain it. We should also keep in mind: what would be the cost of switching to CodePen, if at some point we don't want to maintain our own editor any more? Conclusion: keep developing our own solution. We should be able to change in the future if we don't want to keep maintaining our own solution.
* **Intent to decouple the builder from the examples repo**: let's do it!

### Actions

* Schalk - Add mention about the colour palette to the CSS contribution docs
* Will - review the HTML PR to check (1) it's good enough for user testing and (2) to assess the risk of merging without a proper dev review.
* Kadir - write a screener for the HTML editor user testing
* Schalk - ask devs to review the HTML editor PR [Schalk ~ I have pinged all three in the PR for code review]
* Will - assess how much work is left for the CSS examples
* Will - write a strawman for how to handle non-support of CSS properties/values/things
* Schalk - make sure our contribution docs link to style guidelines, editor configs
* Will - write a user story for HTML editor user testing

## 23 January 2018

### HTML prototype and user testing - Do we have a time schedule for this?

Based on the conversation via email, we can either:

1. Wait another sprint so that I(Schalk) can get the "new" editor, build system etc. ready
2. Explore a different option to prototype the HTML examples that do not depend on the work above

One possible option might be to push a couple of hard coded HTML prototypes to the `gh-pages` branch of the repo. If we then have a macro that can load these pages into an iframe, we can embed them on demo MDN pages and get user testing underway much sooner. This will not block the other work mentioned but, does at a bit to the overall work load.

Again, not a crisis, depending on other front-end work on MDN that might be coming down the pipe. Just something to be cognisant of.

## 16 November 2017

* All the in-flight performance fixes (https://github.com/mdn/interactive-examples/issues/312 and https://github.com/mdn/interactive-examples/issues/311) have landed.

* The "frameless" prototype is now available at https://developer.mozilla.org//en-US/docs/Experiment:InteractiveEditor/Test.Array.prototype.reduce().

Testing suggests that:

* The iframed editor seems to be significantly better on page load than it was before the performance fixes. Current measurements have "visually complete" pretty close to the no-editor original version.

* The frameless prototype is *not* significantly better on page load than the iframed version.

The caveat on "visually complete" comparison is that it includes the time taken to display the page title, and we expect that to be improved soon. That will probably make the no-editor original version much quicker to reach "visually complete".

Suggested way forward:

* wbamberg will roll out the iframed editor on 10 CSS and 10 JS pages. We'll measure changes in some basic metrics after 2 weeks, and then decide whether to roll it out further.

* We'll give up on the frameless version, at least for now. The performance benefits, if they exist at all, are not worth the rework that would be needed at this time.

## 2 November 2017

Schalk has a PR open on Kuma that will enable us to do page load tests with for an iframeless editor integration: https://github.com/mozilla/kuma/pull/4490. Another PR that has been merged is https://github.com/mozilla/kuma/pull/4491 but this won't have an impact yet due to https://github.com/mdn/interactive-examples/issues/311 still being open.

There's also https://github.com/mdn/interactive-examples/issues/312 still open, which will affect page load times.

Will did some performance analysis using webpagetest.org: https://docs.google.com/document/d/1aCFxMwomRT-sU2zwwcnM4TiOcZsDzkkCRbv9pbP-hPg/edit#.

There's still a concern that Google will punish us for degrading page load times.

Suggested way forward:

* block on currently identified performance issues: https://github.com/mdn/interactive-examples/issues/312 and https://github.com/mdn/interactive-examples/issues/311.
* once these are resolved, identify 10 high-traffic CSS pages and 10 high-traffic JS pages, and include the current editor implementation in them.
* let the experiment run for 2-3 weeks, then check to see if page rank has been affected.

## 26 October 2017

I have some more investigation into the performance of the editor itself. It is clear that the biggest challenge is the JavaScript examples, and the reason is clear. Here we are loading in a pretty large dependency we do not require for the CSS examples. There is however no way around it, as we have tried before, and quickly ran into all kinds of problems that CodeMirror solves.

I have however switched to loading CodeMirror and the JavaScript mode dynamically at runtime using RequireJS, and this makes a noticeable difference in terms of perceived performance.

I have also identified two other optimizations:

1. Cache control headers are not being set, which means the static assets are not being cached by the browser. There is currently an issue here[1] to resolve this.
2. RequireJS has an optimization tool that I will use to squeeze the last bit of performance gains out of this. I do not expect it to have that big of in impact in this specific scenario though.

This brings me to a point where there really is not much that can be done to improve the performance of this piece of the puzzle. My attention therefore has now shifted from the interactive editor, to the MDN pages themselves. I am currently doing some exploratory testing to identify bottle necks, and items slowing us down overall.

I am putting together a doc with what I have identified and possible next steps, and will share this with the team as soon as it is ready.

With all of the above said, we should probably make a call with regards to rolling this out to a wider audience. We can wait, and work on improvements on the MDN pages or, we can ship it now.

Shipping it now means:

1. We get feedback from a much wider audience then before
2. We can find out whether the performance impact of the editor is negatively impacting user experience
3. We can continue to incrementally optimize the pages and push updates when they are ready, without feeling rushed.

[1] https://github.com/mdn/interactive-examples/issues/311

## 19 October 2017

Schalk is back \o/.

Our beta testing showed that the UX for the editor is great, but page load time is too slow.
Priority is to get page load time good enough (~10% slower than without the editor). The work is mostly being tracked in this bug: https://github.com/mdn/interactive-examples/issues/283.

Schalk has put together a document discussing our options here: https://docs.google.com/document/d/1UjVvIIEtqFZ9EXHPy1l2Fi1U19FG6U7KEsucODaBn7Q/edit?ts=59e8a427. We discussed this document in the meeting.

There are three main options:

1. make no dramatic changes, but try to make incremental performance improvements and see if we can get there this way.
2. change the UX, so static samples are loaded by default, and the user can active edit mode.
3. load the editor as part of the main page, rather than a remote iframe.

The difficulty with (2) is that it changes the UX. Having spent so much time getting the UX right, we'd prefer not to do this.

We discussed (3) in some detail. We want to keep the same contribution model as we currently have. So we discussed building the example sources as an npm package, the way we do for browser compat, and then having a KS macro fetch that and initialize the editor with it. We need to respect security concerns here though. We discussed perhaps running the JS examples in a node instance, rather than in the page.

Proposal for the next sprint:
  * work on (1), and check results using webpagetest. If it's good enough, ship.
  * otherwise, do an analysis of what it would take to implement (3).

## 14 September 2017

### Beta testing status

* Survey data is still very positive: 152/156 voted yes to see it on more pages.
* GA data is still not useful. We're not yet sampling at 100% and won't until at least next Tuesday.
* An alternative could be Web page test data
  * For CSS (box-shadow): https://www.webpagetest.org/video/compare.php?tests=170914_MZ_a2872e2af5213ea648237b504164fbf2,170914_6F_f985652aac0c7087a7bada58b4d598ba
  * For JS (push): https://www.webpagetest.org/video/compare.php?tests=170914_MG_bf0fc056583b815683203a24b6caef84,170914_T6_e4345a69f3fac742e32e2593ec89b00b
* A lot of "embedLiveSample Error" events (16k per day), should we be concerned?
* Engagement so far for JS:
  * 32,862 page views
  * 5,191 clicked run (16%)
  * 3,273 edited (10%)
* Engagement so far for CSS:
  * 10,184 page views
  * 4,185 selection (41%)
  * 3,311 edit (33%)
  * 721 copy (7%)
### Example writing status

* 

## 6 September 2017

### Beta testing status

* Survey data is still very positive: 126/129 voted yes to see it on more pages.
* GA data is currently not useful because the sample rate is too low. Kadir has filed https://github.com/mdn/interactive-examples/issues/269 for this, and will file a Bugzilla bug for it for John to fix. Thanks John for prioritizing this.
* we have a bug, that the JSRef sidebar macro doesn't play nicely with the A/B testing framework: https://github.com/mdn/kumascript/issues/310. 

### Example writing status

* Mark has added examples for ~50 JavaScript pages
* Jeremie is working on example outcomes. Should he switch to working on interactive examples? Let's wait a bit, until we have page load times from GA. If page load times are bad, we won't be able to ship the editor for a while.

## 31 August 2017

Beta test aka A/B test is now live!

* Kadir is monitoring GA, especially page load. Currently waiting for us to get to statistical significance.
* Schalk will ping jgmize about [gzipping](https://github.com/mdn/interactive-examples/issues/221).
* Everyone will continue to monitor the [Discourse thread](https://discourse.mozilla.org/t/interactive-editors-in-beta/18548/) in case people need help.

## 24 August 2017

Discussed what's left before we can start beta testing: https://docs.google.com/document/d/11OKvBE7EWYmNBycYS0fRLv_hdnjnQLA5HkP5vlSSB2E/edit?ts=5995b29b#.

* getting CSS and JS pages ready: fixing iframe sizes. Kuma PR is awaiting review: https://github.com/mozilla/kuma/pull/4379. After review, needs to be pushed, then we need to test the pages. We could perhaps finish testing the pages by Tuesday.

* creating the survey: the survey Schalk has drafted looks good. Kadir had some feedback, but it shouldn't block.

* integrating the survey: KumaScript PR awaiting review:
https://github.com/mdn/kumascript/pull/291. This could be pushed by Monday. The survey will include the referrer and the user agent string, so we will be able to map responses onto browser types.

* starting the A/B test: this also requires a production push. Once the push is made A/B testing starts automatically. So we will need 2 pushes: one to fix the pages and add the survey, then a second to start the A/B test, assuming the pages look good.

* communicating: we need a Discourse post that we can link to from Twitter etc. Will can write this and Kadir will post, in case Will is still on PTO when we start.

* GA instrumentation: we have everything we need here.

The earliest we could start the best test is therefore Tuesday. This assumes that the pages look good after the Kuma PR is merged.

## 3 August 2017

### Agenda

* Status:
    * Schalk updated the editors with the last set of Brigade feedback
    * AWS hosting is done

* Reviewing the Brigades UX work: what do we think?

* Scheduling user testing

### Meeting notes

#### Reviewing the Brigade's review

* "CSS"/"Output" buttons: these serve 2 potential purposes: (1) as Julia said, to help people understand what the editor is and does, and (2) as Stephanie said, to actually hide the output when the example code is too long to fit. We felt that it's not very effective at (1), but we should consider having to solve (2). In this case it might just be one button, "Hide output"/"Show output". But before we decide to do this, let's see whether we do actually have lots of too-long examples.

* we like having the heading "CSS Demo: Transform Effects" in the editor box instead of above it. We're not sure about the wording. We quite like the dog, and should consider using the Zilla font?

* if we have the heading inside the editor box, then we also like having the Reset button at the top, on the right hand side.

* Copy button: copying is an important use case, but the menu is quite obtrusive and obscures the option above. Can we user test this to see if it's still needed, or if people can figure it out?

* arrow: we like the old arrow, and we like the placement of the arrow outside the box. User test the current implementation

* colors and check mark: start with the current blue and no check mark. Apply green (and check mark) after the user has edited (if the edit is valid of course, otherwise apply orange)

#### Mobile

For mobile, should we use "hide/show output", or stack code and output? We should user test. But this should not block release, because mobile usage is a small part of our total traffic and we are not yet set up to do user testing on mobile.

#### User testing plan

Plan for user testing no earlier than Wednesday next week. Everyone will tell Kadir their availability so we can set up some interviews.

## Action Items

* Will: file a bug for scrollbars appearing in CSS choices
* Will: file some bugs for Brigade UX comments
* Schalk: Update staging pages to load iframe content from S3
* Schalk: Move reset button to header for CSS examples

## 27 July 2017

### Agenda

* What's still blocking us from beta testing?
* Dependency on article page redesign?
* Brigade feedback (and feedback on the feedback)
(** Schalk ~ I have made some consolidations https://github.com/mdn/interactive-examples/wiki/Feedback and https://github.com/mdn/interactive-examples/wiki/Revised-feedback-from-The-Brigade)
* User testing
* Functional testing: had some good comments from Chris, let's get more testing via Discourse.

### Notes

* What's still blocking us from beta testing?
    * updating the designs with the Brigade's recommendations (see below)
    * user testing, and updating with results
    * ** not* AWS work

* Brigade feedback: Schalk will implement the Brigade's feedback
    * Implement colour palette - https://github.com/mdn/interactive-examples/issues/141
    * Apply style changes for CSS editor - https://github.com/mdn/interactive-examples/issues/143
    * Apply style changes for JS editor - https://github.com/mdn/interactive-examples/issues/144

* User testing
    * Kadir will schedule some interview for Wed/Thu next week. Aim for 5 successful interviews. We need 2 people to run each.

* Beta testing
    * Will will get started on a plan for beta testing: which pages to test, how to get feedback

* Functional testing
    * Will will ask in Discourse for more functional testing.

## 19 July 2017

### Brigade Review and Feedback

[Here is the brief I drew up for them](https://docs.google.com/document/d/1bQZm9BpHcbGnitmKR-2w_YVRT7SzV-xrAlf-vhtyrbA/edit) to use as a reference for review and feedback. We probably want to have this happen async, instead of delaying it just so everyone can be in the same room at the same time.

### User testing

Need to decide when/where to fit this into the flow. Probably makes more sense to wait until we get feedback from Brigade. Reason being, feedback from user testing now, will be on an old design we will replace.

### Beta testing

The is dependant on the above being done, and any work that leads from that.

## Notes

* Have access to The Brigade for the next sprint
* Have a meeting tomorrow to ask for visual and UX feedback on the interactive example editors
* Will know when during the next sprint we can expect feedback from The Brigade

Internal functional testing can be useful during the first week of the sprint. This should however not include anything visual, simply functional.

We are going to hold of on full user testing until after receiving feedback from Brigade, and the feedback has been integrated into the editors.

### Action Items

Kadir will run with organising candidates for user testing after the above. This is currently planned for the week of 31 July 2017.

Schalk to look at dropping CodeMirror for the JS examples, and instead use Prism for both. If this proves to be more effort than it is worth, look at tweaking the Prism theme to make the display of highlighted fit the current MDN theme closer.

Will will write a US for the next sprint for people to try out the code editors for *functional* problems, and also start a Discourse topic asking for people to try them out.

## 13 July 2017

### AWS

Schalk to send email to John, Ryan, and Josh to discuss implementation and timelines.
Email sent: https://github.com/mdn/interactive-examples/issues/54#issuecomment-315133879

### GA Instrumentation

Items to implement are those mentioned by Stephanie here:
https://github.com/mdn/interactive-examples/issues/55#issuecomment-305278360

The copy/paste event tracking is an optional, nice to have.

### UI/UX Review

Schalk and Stephanie will continue doing a review of the live editors, especially the CSS editor, in order to identify and implement improvements. During the week of 17-21 July 2017, we will look at setting up a couple of user testing sessions to get feedback on the work done by Stephanie and Schalk.

Based on the feedback during these sessions, we will decide to either do another iteration or, launch the beta testing phase on developer.mozilla.org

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

### Notes

#### Release blockers

* AWS: https://github.com/mdn/interactive-examples/issues/54 is still a clear blocker for release. Will: ask Kadir to ensure that we have people to work on this.
* Instrumentation: https://github.com/mdn/interactive-examples/issues/55. Stephanie has made some suggestions for things to instrument. Will: ask Kadir to add to this list. Schalk can work on adding support for this, and can add more things as they come up.
* Style/design review: https://github.com/mdn/interactive-examples/issues/68, but also raised in SF testing. Stephanie will take a day this week to do a full design review, with an eye to the new design.

#### Making the CSS editable

We talked about proposed options to make the CSS more obviously editable. The feeling is that we should not make any big changes now (like expanding the editor for the selected row). We should look at smaller tweaks within the existing design. This can be done as part of the design review.

#### Detailed All-Hands feedback

There are UX things in here that need to be fixed but should be small in scope. There are some other "nice to have" things that aren't blockers. Agreed that CSS transitions would be really nice to have, and probably easy to add. Agreed that linking to docs is not needed and not obviously desirable either.

Will will file bugs for anything that looks like we might want to do it.

#### More user testing

Kadir wants to schedule some more user testing. We should not do this until the design updates have been made.

#### Release plan

We don't necessarily need to A/B test, if all we are concerned about is page load time. We can start with a beta test, and measure page load using that.

Proposal:

(1) start with beta test, along with a blog post so people know about it.

(2) In the beta test, we could also have either:
* a very short survey "(1) did you like it? (2) why?"
* just a "did you like it" question.

The model for this is the compat table redesign, which got some useful feedback this way.
Our feeling was that a survey might be better (if people don't like it, it would be helpful to get some idea why (broken? slow? unituitive?)).

For beta, we need the design updates, but not necessarily the AWS work, as our beta testing population is so much smaller than release.

One issue is that there's no mechanism for waffling macros. Stephanie will think about that.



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