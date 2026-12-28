# This is a fork for Volumio 4!!

The original project is located at https://github.com/dhrone/pydPiper. Unfortunatly, it is not maintained anymore and is not compatible with Python 3.

cedricp has done a great job in updating the code for Python 3 and making the configuration for Volumio3 and the OLED 2x16 lines.

This repo is a fork of cedricp/pydPiper repository and makes display work for Volumio 4 with a RASPDAC with Winstar OLED 16x2 lines 

## How to install

First, install Volumio 4 with the standard installation and configure it at your needs. 

Once it is done, you can go on with pydPiper installation in a ssh session (you will need ot authorize ssh first in http://volumio/DEV/ , ssh access codes volumio/volumio).

* If necessary, install git and then clone this project in /home/volumio :

`sudo apt update`<br>
`sudo apt install -y git`<br>
`cd /home/volumio`<br>
`git clone https://github.com/bernard-dandrea/pydPiper.git ~/pydPiper`<br>

* Install Python3 and necessary packages:
  
`sudo apt update`<br>
`sudo apt install -y git python3 python3-pip python3-venv netcat-openbsd`<br>
`sudo apt install -y liblgpio-dev python3-lgpio swig`

* Create a virtual environment for Python 3

`cd ~/pydPiper`<br>
`python3 -m venv .venv`<br>
`source .venv/bin/activate`

* Install python modules

`pip install --upgrade pip`<br>
`pip install -r requirements.txt`<br>

Test it with

`cd ~/pydPiper`<br>
`python3 -m app.pydPiper`

It should work directly with a standard installation of volumio 4 and a winstar 2x16 OLED display found on RASPDAC of first generation (as on the photo).

If it does not work, look at the log displayed by the program.

You may have to adapt the configuration file `~/pydPiper/pydPiper.cfg` if you have a different OLED display (`pages_raspac_80x16.py` is used in the provided configuration file). Also, you can change the informations displayed by updating the page file configured in the pydPiper.cfg file. For that, look at the documentation provided in doc directory which comes from the dhrone/pydPiper initial project.

To auto start the display module, 

`sudo cp ~/pydPiper/pydpiper.service /etc/systemd/system/pydpiper.service`<br>
`sudo systemctl daemon-reload`<br>
`sudo systemctl enable pydpiper.service`<br>
`sudo systemctl start pydpiper.service`<br>

![status](docs/status.png)

check with :
`sudo systemctl status pydpiper.service`<br>

![raspdac](docs/raspdac.jpg)

Following all these steps, OLED display should show the music played by Volumio. 

# Initial documentation of pydPiper ![splash](app/displays/images/pydPiper_splash.png)

A python program written for the Raspberry Pi that controls small LCD and OLED screens for music distributions like Volumio, MoodeAudio, and Max2Play.

## Features

* Supports multiple music distributions including Volumio (v1 and v2), MoodeAudio, and Max2Play
  * Runs inside a Docker container to increase stability.  This decouples pydPiper from the distribution you run it on.
* Screens are fully user definable
* Supports a rich set of system and environmental variables including local weather
* Compatible with the Winstar WEH and WEG OLED displays
* Compatible with HD44780 style LCD displays (both I2C and Parallel interface)
  * Compatible with SSD1306 style displays (I2C only)
* Fully graphics based in its backend allowing any arbritrary font, character set, or image to be displayed if the hardware supports it.
  * For LCD character based displays will dynamically generate custom characters to support characters missing from the font table.  This feature can also be used to display some graphical content on character-based displays though this is limited by the small amount of memory available for customer characters on HD44780 based displays.
* NEW! A configure function is not included to allow pydPiper to easily be set up for different displays and music distributions

## Display configuration

pydPiper now has standard page files for the displays that it supports.  If the standard display configurations do not meet your needs, you can create your own.  You will need to understand how the pages file system works to accomplish this.

pydPiper displays are configured based upon three key concepts.  The first concept is the widget.  Widgets are used to draw a particular type of content on onto the screen.  There are widgets for displaying text, drawing lines and rectangles, displaying images, or showing a progress bar.  The next concept is the  canvas.  Canvases are collections of widgets where each widget is placed at a particular place within the canvas.  You will typically create a set of canvases that are the same size as your display with each canvas dedicated to a particular display purpose (e.g. show artist, display time).  The last concept is sequences.  A sequence is an ordered list of canvases that are displayed in turn when the sequence is activated.  There should be a sequence for each mode that the music player uses (e.g. play, stop).  Sequences are controlled through conditional expressions which are boolean logic statements.  If the statement evaluates to True, the sequence is activated.  If it is false, the sequence remains dormant.  In addition, each canvas within a sequence can also have a conditional statement to control whether the canvas gets displayed when its turn within the sequence occurs.  Here is a short example.

```
FONTS = {
	'normal': { 'default':True, 'file':'latin1_5x8_fixed.fnt','size':(5,8) },
}

WIDGETS = {
	'artist': { 'type':'text', 'format':'{0}', 'variables':['artist'], 'font':'normal' },
	'title': { 'type':'text', 'format':'{0}', 'variables':['title'], 'font':'normal' },
  'time': { 'type':'text', 'format:Time\n{0}', 'variables':['utc|timezone+US/Eastern|strftime+%-I:%M'], 'just':'center', 'size':(80,16) }
 }

CANVASES = {
	'playingsong': { 'widgets': [ ('artist',0,0), ('title',0,8) ], 'size':(80,16) },
}

SEQUENCES = [
	{
		'name': 'seqPlay',
		'canvases': [ { 'name':'playingsong', 'duration':15 } ],
		'conditional': "db['state']=='play'"
	},
	{
		'name': 'seqStop',
		'canvases': [ { 'name':'time', 'duration':9999 } ],
		'conditional': "db['state']=='stop'"
  }
]
```

This simple example will display the artist on the top line and the title on the bottom line of the display if the system is playing a song.  If the player is stopped, it will display the current time centered on the display.  Full documentation for configuring the display will be found in docs/display.md once I've written it.

Standard display configurations are available

| page file           | Appropriate for       |
| --------------------- | ----------------------- |
| pages_weh_80x16.py  | Winstar WEH displays  |
| pages_weg_100x16.py | Winstar WEG displays  |
| pages_lcd_16x2.py   | HD44780 16x2 displays |
| pages_lcd_20x4.py   | HD44780 20x4 displays |

For further documentation, look at the doc directory or directly at initial project https://github.com/dhrone/pydPiper
```
