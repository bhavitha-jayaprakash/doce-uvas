# Doce Uvas

A simple midnight web ritual for the Spanish **12 Grapes of Luck** (*Las doce uvas de la suerte*) New Year's tradition.

**Live Demo:** [[your-link.vercel.app](https://uvas-de-suerte.vercel.app)]([https://your-link.vercel.app](https://uvas-de-suerte.vercel.app))
**Live Demo:** 

---

## About the Tradition
Originating in Spain, *Las doce uvas de la suerte* is a New Year's Eve custom where you eat 12 green grapes—one for each chime of the clock at midnight. Each grape represents one month of the coming year, welcoming good luck and a fresh start.

## Why I Built This
Doing this outside Spain usually means juggling a paper list of wishes, checking the clock, and trying to hit play on a YouTube bell video at the exact second. I built this to remove that hustle—just type your 12 wishes beforehand, keep the tab open, and focus on the moment while the countdown, chimes, and sliding wishes handle themselves.

## Simple Architecture
* **Zero frameworks, zero backend:** Built as a single `index.html` file using plain HTML, CSS, and JavaScript.
* **100% private by design:** Wishes live only in the active browser tab's memory—no database, no accounts, and refreshing clears everything.
* **Audio & visuals:** Synthesizes an echoing clock-tower bell via the Web Audio API, paired with local audio tracks (`music.mp3`, `firework.wav`, `cheer.wav`) and HTML5 Canvas animations for snow, stars, and fireworks.
* **Two modes:**
  * **Live Midnight:** Syncs to the user's local timezone and unlocks only between **Dec 31, 11:00 PM** and **Jan 1, 1:00 AM** every year.
  * **Practice / Test:** Lets anyone set a custom clock time to rehearse the 10-second countdown and 3-second chime pace anytime.

## Run Locally
Clone or download the folder and open `index.html` in any browser. Make sure `music.mp3`, `firework.wav`, and `cheer.wav` are in the same directory.

## License
MIT
