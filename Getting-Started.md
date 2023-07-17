Dev Timer is a very simple library to help you implement timings in your code. It's designed to stay precise over time.

## Features

* 🤩 Extremely easy to use, even for beginners
* 🪶 The zipped package is really lightweight
* ⚙️ Unless native Javascript methods, it doesn't drift over time
* 🥳 100% JS / TS 
* 🤓 Minified ( soon )

## Usage

You can find the documentation [here](https://github.com/BOT-maKeR-0000/dev-timer/wiki).
To find more examples, please refer to [examples folder](https://github.com/BOT-maKeR-0000/dev-timer/tree/main/examples) or [step by step examples](https://github.com/BOT-maKeR-0000/dev-timer/wiki/examples).

### Basic Example :

```js
const { Timer } = require('dev-timer');

// Create a new timer instance with a 15 seconds duration
const timer = new Timer(15000); 

timer.start(); // Start the timer

// Add a callback to be called when the timer ends
timer.onEnd = ()=>{
    console.log('Timer ended');
}
```