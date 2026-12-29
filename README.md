# Spacebar Speed Test

A free browser demo that measures how fast you can press the spacebar.

## How PPS is measured

Presses per second (PPS) = total counted spacebar presses divided by the test duration in seconds. The included `index.html` runs a 10-second test: the first press starts the timer, each genuine `keydown` for the spacebar counts once (held-key auto-repeat events with `event.repeat` are ignored, and page scrolling is prevented), and when time expires the page shows your total presses and PPS. For example, 73 presses in 10 seconds is 7.3 PPS.

## Run the demo

Open `index.html` in any modern browser, or use the GitHub Pages version of this repository if enabled. No install, account, or download is needed.

## Full tool

Disclosure: this project is published by Spacebar Clicker Hub. For 1-60 second tests and more options, use the full free tool at [Spacebar Clicker Hub](https://spacebarclickerhub.com/).
