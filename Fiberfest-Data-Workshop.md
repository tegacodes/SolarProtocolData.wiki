## Session 1
#### Intros 
* What is your experience? What is your interest in the project/workshop? 

_Our goals:_
* Co-designing Solar Protocol project
* Experimentation with project and design ideas for SP network
* Feedback and input on the API and network data

#### Tour of solar protocol
* [Project website](http://solarprotocol.net/api/v2/)
* [Zine on hardware and assembling server.](http://lowcarbonmethods.com/local/zine.html)
* Overview of [hardware](https://docs.google.com/document/d/1JErF9BTZ0PJqTYizKsbufNywM0OAiGEPdE7eItEyTxQ)

#### Overview of technical ideas:
* Terminology
  * “Active server”
  * “Point of entry”
* Intro to charge controller and data collected
  * What is each datapoint and what does it mean?
  * Intro to [API documentation](http://solarprotocol.net/api/v2/) and tour of the explorer page 
  * Data formats and network data 
    * "PV-power" to determine which server is producing the most energy. "PV-power-H" dead value. "datetime" is local time for the active server. "scaled wattage" scales the W it down to equivalent for a 50W module. "battery voltage" changes based on how charged the battery is. battery-percent" indicates how charged the battery is.
    * Duration inputs in the API explorer returns the data from calendar days.
* Overview of examples in [Gizeh](https://github.com/Zulko/gizeh) and [p5.js](https://p5js.org).
  * What is the difference between these.
  * How to run python scripts on the local server.

#### Introduce and discussion of projects
* Key examples of [resources](https://github.com/tegacodes/SolarProtocolData/wiki/Resources)
* [Data project prompts](https://github.com/tegacodes/SolarProtocolData/wiki/Data-Workshop-Prompts)

#### To do for next class:
* create a program that makes an api call and displays the data in some way. 
* Ideate one or more concepts for a project. 
* Read [Feminist server manifesto](https://areyoubeingserved.constantvzw.org/Summit_afterlife.xhtml)
* Optional reading Joana Moll [Deep Carbon](https://researchvalues2018.wordpress.com/2018/01/03/joana-moll-deep-carbon/).

## Session 2
#### Respond to student projects on a case by case basis
#### Breakout groups and deeper dives into aspects of the system:
* Eg. static web development such as Jinja => https://jinja.palletsprojects.com/en/3.0.x/ 
* Weather and environmental data

## Session 3
* Troubleshoot projects
* Project/concept share and discussion with Design Track group


## Troubleshooting Gizeh installs:
* Thread on installing on windows: https://github.com/Zulko/gizeh/issues/19 
