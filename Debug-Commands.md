<br />

**Table of Contents**
- [controller.js](#controllerjs)
- [timer.js](#timerjs)
- [self.js](#selfjs)
- [experiment.js](#experimentjs)
- [utils.js](#utilsjs)
- [related](#related)

--------

### <a name="controllerjs" /> controller.js

**dispatch**  
&nbsp;Dispatches a route to all route dispatch channels (behavior, context, and featureUse).

*Usage:*  
`dispatch <route>`

*Example:*  
`dispatch chrome click tabbrowser-tabs`

**behavior**  
&nbsp;Dispatches a route to the behavior channel.

*Usage:*  
`behavior <route>`

*Example:*  
`behavior chrome click tabbrowser-tabs`

**context**  
&nbsp;Dispatches a route to the context channel.

*Usage:*  
`context <route>`

*Example:*  
`context chrome click tabbrowser-tabs`

**featureUse**  
&nbsp;Dispatches a route to the featureUse channel.

*Usage:*  
`featureUse <route>`

*Example:*  
`featureUse chrome click tabbrowser-tabs`

**command**  
&nbsp;Carries out a controller command. Note that controller commands are different from debug commands.

*Usage:*  
`command <command>`

*Example:*  
`command open url -l www.mozilla.com`

**deliver**  
&nbsp;Delivers a certain feature recommendation.

*Usage:*  
`deliver <recommendation-id>`

*Example:*  
`deliver redditEnhancementSuite`

**schedule**  
&nbsp;Schedules delivery of a certain feature recommendation to be delivered at a random time.

*Usage:*  
`schedule <recommendation-id>`

*Example:*  
`schedule redditEnhancementSuite`

**route**  
&nbsp; Modifies the existing routes.

*Usage:*  
`route coeff <coefficient>`
&nbsp;Scales all the trigBehavior routes associated with the stored recommendations.

*Example:*  
`route coeff 2`
&nbsp;For instance, a recommendation with the trigBehavior "chrome click tabbrowser-tabs -c >40" is turned into "chrome click tabbrowser-tabs -c >20".

**status**  
&nbsp;Returns or sets the status of a recommendation.

*Usage:*  
`status <recommendation-id>`
`status <recommendation-id> <newStatus>`

*Example:*  
`status redditEnhancementSuite inactive`

**delmode**  
&nbsp; Modifies the recommendation delivery mode.

*Usage:*  
`delmode observ_only <true|false>`

*Example:*  
`delmode observ_only true`

**load**  
&nbsp; Loads one or multiple feature recommendation(s) from a file into the recommendations' database.

*Usage:*  
`load <filename> <recommendation-id>`  
`load * <recommendation-id>`  
&nbsp; Loads the recommendation from the default file, i.e., recommendations.json.  
`load <filename> *`  
&nbsp; Loads all the recommendations from the specified file.  
`load * *`  
&nbsp; Loads all the recommendations from the default file.  

*Example:*  
`load * redditEnhancementSuite`

**recs**  
&nbsp; Shows a list of the ids of existing recommendations filtered by status.

*Usage:* 
`recs [<status>]`

*Example:*   
`recs`  
`recs outstanding`


----------

### <a name="timerjs" /> timer.js  

**silence**  
&nbsp; Starts the silence period.

*Usage:*  
`silence`

**isSilent**  
&nbsp; Returns whether the silence period is ongoing. 

*Usage:*  
`isSilent`

**endSilence**  
&nbsp; Ends the silence period.

*Usage:*  
`endSilence`

**time**  
&nbsp; Modifies different time attributes.

*Usage:*  
`time set <time-type> <new-time>`  
time-type is one of {et, tick_length_s, st-diff}

*Example:*  
`time set et 50`  
`time set tick_length_s 120`  
`time set st-diff -20`

----------

### self.js

**uninstall**  
&nbsp; Uninstalls the extension.

*Usage:*  
`uninstall`

**disable**  
&nbsp; Disables the extension.

*Usage:*  
`disable`

--------
### <a name="experimentjs" /> experiment.js

**stage**  
&nbsp; Forces a specific stage in the experiment.

*Usage:*  
`stage force <stage-name>`   
`stage force none`

*Example:*  
`stage force intervention*   

--------
### <a name="utilsjs" /> utils.js

**isVidTabOpen**  
&nbsp; Checks whether one of the open tabs contains one of the popular video websites.

*Usage:*  
`isVidTabOpen`


--------



## <a name="related" /> Related

- An overview of the debug page: [video](https://youtu.be/zdrzrZmu4jo)




