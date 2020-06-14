
ShareNow app logs telemetry to [Azure Application Insights](https://azure.microsoft.com/en-us/services/monitor/). You can go to the Application Insights blade of the Azure App Service to view basic telemetry about your services, such as requests, failures, and dependency errors, custom events, traces.

App integrates with Application Insights to gather bot activity analytics, as described [here](https://blog.botframework.com/2019/03/21/bot-analytics-behind-the-scenes/).

<----TODO---->

App logs a few kinds of events:

`Events` logs keeps the track of application events and also logs the user activities like:
- Click throughs on content posts created
- Average number of users creating content posts
- Number of posts created per week/month
- Total and Unique Users per month
- Average Response Time

`Exceptions` logs keeps the records of exceptions tracked in the application.

 *Application Insights queries:*
 
- This query gives total number of clicks on created posts.
```
customEvents 
| where name contains "..." | summarize count() by name
```

- This query gives average number of users creating content posts.
```
customEvents 
| where name contains "..." | summarize count() by name
```

- This query gives number of posts created per week/month.
```
customEvents 
| where name contains "..." | summarize count() by name
```

- This query gives total and unique users per month.
```
customEvents 
| where name contains "..." | summarize count() by name
```

- This query gives average response time of requests.
```
requests 
| summarize avg(duration)