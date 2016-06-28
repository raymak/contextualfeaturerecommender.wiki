The current CFR addon has been developed to be deployed as an experimental study. This study intends to answer the following questions.

- Does providing personalized proactive feature recommendations help users discover Firefox features that are relevant to them?
- What is the best way to time the delivery of proactive notifications?

## Conditions

This study is a between-subject randomized experiment. Each individual user will randomly receive one of the 12 possible variations of the addon. These variations differ over three dimensions. The following tables lists these dimensions along the levels they could take.

: Factor :                |: Levels :
 -------                  | ------   
 prediction sensitivity   | low, high 
 rate limit               | 1 per day, 1 per hour 
 moment of delivery       | random, interruptible, in-context

## Study stages

This study has three stages: 1. first observe-only period (~1 week) 2. intervention (~3 weeks) 3. second observe-only period (~1 week). During the observe-only period users receive no notifications but the addon logs their Firefox feature usage to detect usage of the recommended features. At the end of the study period (~5 weeks) the addon cleans up the stored client-side data and self-destructs.

## Data collection

The collected data serves two purposes: 1. inferring appropriate feature recommendations 2. answering study questions. The former is stored on the client side and removed after the study. The latter is sent to the Shield server and is as anonymized as possible and contains only high level behavior information.

**NOTE**: everything inside 

### Client-side

Client-side data is stored in files in the user profile directory and includes:

- # of basic chrome element events such as clicking tabs, switching tabs, opening tabs, clicking on toolbar buttons, etc
- # of various hotkeys used
- # of Firefox events such as shutdown and start up.
- # of visits to some well-known host names
   - youtube.com
   - reddit.com
   - facebook.com
   - amazon.com
   - pinterest.com
   - imdb.com
- # of visits to some well-known web apps
   - Google Drive
   - Google Calendar 
   - Google Docs
   - Twitter
   - Slack
   - Gmail
- Aggregate # of visits to some well-known website categories
   - Academic: IEEE Xplore, Google Scholar, Science Direct, ACM DL
   - Search: Google, Bing, Yahoo
   - Vertical Search: Google Maps, IMDB, Wikipedia, Stack Overflow, Yelp
   - Weather: weather.com, The Weather Network, weather.gc.ca, AccuWeather, wunderground.com, weather.gov, Yahoo! Weather
   - Translation: Google Translate, translate.com, freetranslation.com
   - Web Apps: gDrive, gCal, gDocs, Twitter, Slack, gMail
- # of addon installations
- # of downloads
- # of session restores
- # of Firefox profiles
- # of times various Firefox Dev tools are used



 
 

