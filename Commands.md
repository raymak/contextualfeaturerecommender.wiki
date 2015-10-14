### controller.js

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
`deliver <recommendationId>`

*Example:*  
`deliver redditEnhancementSuite`

**schedule**  
&nbsp;Schedules delivery of a certain feature recommendation to be delivered at a random time.

*Usage:*  
`schedule <recommendationId>`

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
`status <recommendationId>`
`status <recommendationId> <newStatus>`

*Example:*  
`status redditEnhancementSuite inactive`

**delmode**  
&nbsp; Modifies the recommendation delivery mode.

*Usage:*  
`delmode observ_only <true|false>`

*Example:*  
`delmode observ_only true`

**load**  
&nbsp; Loads one or multiple feature recommendation(s) from a file into the recommendations' databse.

*Usage:*  
`load <filename> <recommendationId>`  
`load * <recommendationId>`  
&nbsp; Loads the recommendation from the default file, i.e., recommendations.json.  
`load <filename> *`  
&nbsp; Loads all the recommendations from the specified file.  
`load * *`  
&nbsp; Loads all the recommendations from the default file.  





