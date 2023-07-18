All examples are written for NodeJS. You can use them in a browser by following the installation steps listed in [Installation Wiki section](https://github.com/BOT-maKeR-0000/dev-timer/wiki/Installation). ( don't forget to remove the NodeJS import statment - the first line )

## Basic

This is a basic example of the dev-timer library that prints a message when the timer ends (after 15 seconds).

```js
// Remove this line and refer to installation wiki page to use it in a browser
const { Timer } = require('dev-timer');

// Create a new timer instance with a 15 seconds duration
const timer = new Timer(15000); 

timer.start(); // Start the timer

// Add a callback to be called when the timer ends
timer.onEnd = ()=>{
    console.log('Timer ended');
}
```

## Clock

A simple example of the use of the dev-timer library that prints the time left to the timer every second.

```js
const { Timer } = require('dev-timer');

// Create a new timer instance with a 15 seconds duration
const timer = new Timer(30000); 

timer.start(); // Start the timer

// Execute the function every second (1000ms)
timer.addEventListener(1000, ()=>{
    console.log(`Time left: ${timer.formatTime(timer.timeLeft, 'ss.mss')}`);
});
```