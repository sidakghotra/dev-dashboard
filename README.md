# Dev Dashboard

A personal browser dashboard I built to use as my homepage while coding. Has a live clock, weather, a pomodoro timer, a task list, and some rotating dev quotes.

## What it does

- Shows the current time and date with a greeting based on the time of day
- Weather widget that pulls live data from OpenWeatherMap (free API)
- Pomodoro timer with a focus/break cycle and session tracking
- Task list that saves to localStorage so it sticks around when you close the tab
- Dev quotes that you can refresh whenever

## How to use it

Download the files and open index.html in your browser. That is it, no setup needed.

For weather to work you need a free API key from openweathermap.org. Sign up, grab the key, and paste it into the weather widget when you first load the page. It saves your city and key so you only have to do it once.

## Stack

Just HTML, CSS, and vanilla JavaScript. No frameworks, no build tools, nothing to install.

## Notes

You can change the pomodoro times by editing the durations in the phases array near the top of the script section. Default is 25 min focus, 5 min short break, 15 min long break with a long break every 4 sessions.
