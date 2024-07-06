# Thargoid Titan Health Tracker

Welcome to the Thargoid Titan Health Tracker! This tool helps you monitor the health and status of a Titan in real-time with customizable visual and functional settings.

Home page of the tracker : https://citillara.fr/elite/titan/

## Features

The tracker allows users to customize the display and behavior through URL parameters. Here’s how you can tailor the tracker to your preferences:

### Customization Parameters

1. **Title Color**
   - `title-color=<hex_color>`
   - Changes the color of the title.
   - Example: `?title-color=FF5733`

2. **Progress Color**
   - `progress-color=<hex_color>`
   - Alters the color used to display the Titan's health.
   - Example: `?progress-color=00FF00`

3. **Speed Color**
   - `speed-color=<hex_color>`
   - Adjusts the color of the speed indicator, showing the rate of health decrease per hour.
   - Example: `?speed-color=FFFF00`

4. **Estimated Time to Death (TTD)**
   - `ttd=on`
   - Displays the estimated time until the current Titan heart is destroyed.
   - Example: `?ttd=on`

5. **Auto-Refresh**
   - `no-refresh`
   - Disables the auto-refresh feature, useful for users who are modifying the CSS.
   - Example: `?no-refresh`

6. **Font**
   - `font=<font_name>`
   - Changes the font used on the page. Note: the font must be installed locally, except for Eurostile, which is served by the server.
   - Example: `?font=eurostile`

## Usage Example

To use these parameters, append them to the URL like so:

https://citillara.fr/elite/titan?ttd=on&speed-color=FFFF00&font=eurostile

It works also for the subpages like: 


https://citillara.fr/elite/titan/indra??ttd=on&speed-color=FFFF00&font=eurostile


This example sets the speed indicator color to yellow, changes the font to Eurostile, and displays the estimated time until the Titan's heart dies.

## Feedback

Feel free to provide feedback or report issues by contacting me through Discord (@citillara) on one of the Elite Dangerous discord (Displayed as CMDR Rydianna on AXI's discord)

