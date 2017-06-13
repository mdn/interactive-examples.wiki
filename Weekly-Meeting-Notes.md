## 13 June 2017

### Conditionally show live examples based on feature detection
https://github.com/mdn/interactive-examples/issues/33

Should we include a custom build of https://modernizr.com/download?setclasses or should we roll our own that we build up over time as we need extra checks?

### Typing "while(1){}" then clicking "Run" hangs the browser
https://github.com/mdn/interactive-examples/issues/50

I am thinking one of three things:

1. To really know if the code is dodgy we probably need to run the code through a parser or linter
2. If run through a linter, it would ignore style things and only flag true error cases, like infinite for loops
3. We are really protecting the user from themselves here so, keep as is i.e. if they enter code that will cause an infinite loop, it will only affect them, no other user. Side note: I am able to crash jsFiddle using a common infinite while loop or for, for that matter ;p
4. This seems more serious to me, we are using eval. I am kinda uncomfortable with it so I am thinking:
4.1 Is there a way to use CodeMirror to execute the function safely
4.2 We find a way to not use eval but instead use .call or something safer

### Planning session at the SF All-Hands?