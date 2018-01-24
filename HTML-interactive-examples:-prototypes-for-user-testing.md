This is a spec for prototypes for HTML interactive examples user testing.

For HTML examples, we think we need:

* 2 input editor panes, one for HTML and one for CSS. The HTML one should be highlighted: the CSS is more informational, in case people get confused that copy-pasting just the HTML doesn't appear in the way they expect.

* one output pane, showing the rendered page.

* 2 buttons, one to update the output pane and one to reset.

We might also need a JS pane for input elements. I think perhaps we should rule that out of scope for now though.

We should consider syntax highlighting for the HTML and CSS panes, and maybe error checking and highlighting. I'm not sure if these need to be in scope for the prototype. Maybe syntax highlighting should, but not error checking.

The prototypes should be presented in MDN pages, or at least in things that look and behave like MDN pages. They don't have to use any of the interactive-examples code though.

We should have prototypes for at least one HTML element, perhaps 2 or 3. Perhaps `table`? It's worth at least considering another one, preferably one that has quite different properties. Perhaps `section` or another element that really needs some CSS to show the effect, then it would be a sharper test of the usability of the CSS pane.

## Questions we want to answer

* tabs or tiles: we're not sure whether the HTML+CSS should be presented tabbed or tiled. We prefer tabs, but will anyone notice the CSS tab? We could test both variants, or could just test whether people notice the CSS tab (since we would prefer the tabbed variant, if it is usable).

* buttons and button labels: will people understand what the buttons do? Should we display the output (a) on page load (as we do for CSS) or (b) only after clicking a button (as we do for JS). I feel (a), but we could see how people respond.

* is the editor obviously editable? Do people edit it? Do they understand that they have to click the button to see the effect?

* if people make a mistake and we have error highlighting, do they see it and understand what it is telling them?

* do people understand the connection between the HTML and CSS panes?