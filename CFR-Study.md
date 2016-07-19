The current CFR addon has been developed to be deployed as an experimental study. This study intends to answer the following questions.

- Does providing personalized proactive feature recommendations help users discover Firefox features that are relevant to them?
- What is the best way to time the delivery of proactive notifications?

## Conditions

CFR study is a between-subject randomized experiment. Each individual user randomly receives one of the 12 possible variations of the addon. These variations differ over three dimensions. The following tables lists these dimensions and the levels they could take.

   Factor                 |  Levels 
 -------                  | ------   
 prediction sensitivity   | low, high 
 rate limit               | 1 per day, 1 per hour 
 moment of delivery       | random, interruptible, in-context

This means a user can get the low-sensitivity|1-per-day|interruptible-moment variation of the addon.

## Study stages

This study has three stages: 1. first observe-only period (~1 week) 2. intervention (~3 weeks) 3. second observe-only period (~1 week).

During the observe-only period users receive no notifications but the addon logs their Firefox feature usage to detect usage of the recommended features. At the end of the study period (~5 weeks) the addon cleans up the stored client-side data and self-destructs. The user is then directed to a Survey Gizmo survey, where they answer questions related to their experience of using the addon. The randomly generated user id is also collected by the survey as a URL variable.

## Data collection

The collected data serves two purposes: 1. inferring appropriate feature recommendations 2. answering study questions. The former is stored on the client side and removed after the study. The latter is sent to the Shield server and contains high level behavior information.

The current list of all implemented feature recommendations with their components is found [here](https://docs.google.com/spreadsheets/d/1_Q43fWRcDWE78NgK-Rlm4XSze2jSTk2cEPGr4pZw-L4/edit?usp=sharing). This list shows how the collected data is used for inference purposes. Note that the entries that have the "privacy-invasive" tag are not included in the CFR study for privacy concerns.

**NOTE**: any user activity inside private browsing mode is totally ignored. The addon is essentially blind to what the user does inside a private window.

### Client-side

Client-side data is stored in files in the user profile directory and includes:

- # of basic chrome element events
   - opening tabs
   - closing tabs
   - copying
   - pasting
   - pinning tabs
   - clicking toolbar buttons
   - reload button
- # of various hotkeys used
- # and date of Firefox events
   - start up
   - shutdown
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
- # of search aliases (smart keywords)
- Installed Firefox channel

### Server-side

Data is collected on the server side in real time using custom "x-contextual-feature-recommendation" Telemetry pings. It is sent as separate messages for separate events. Each user has a randomly generated user ID. This ID as well as the Telemetry client ID and Telemetry environment data will be attached to every message collected on the server. We will remove IP addresses for the final storage of data. 

The format of the messages sent to the server will be JSON and they could include:

- Name of installed Firefox extensions
- Loading and unloading of the addon with its reason, e.g. install, startup
- Addon prefs
- Stage and status of the experiment
   - includes flags that indicate a change in the status of the addon
- Default Firefox UI elements that are missing, e.g. if the user has removed the home button
- Errors in code execution
- Updates in state of feature recommendations
- Users' interactions with the notification panel
- Start up and shutdown dates
- Duration of long inactivity periods
- Total duration and duration of activity
- Insightful preference entries
   - browser.search.defaultsearchengine
   - privacy.donottrackheader.enabled
   - privacy.donottrackheader.value
   - places.history.enabled
   - browser.tabs.remote
   - browser.tabs.remote.autostart
   - services.sync.enabled
   - browser.uiCustomization.state
   - toolkit.telemetry.archive..enabled
   - browser.urlbar.suggest.searches
   - browser.urlbar.userMadeSearachEngineSuggestionsChoice
   - app.update.enabled

 
 

