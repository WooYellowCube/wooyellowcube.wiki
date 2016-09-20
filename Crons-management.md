WooYellowCube contains 3 crons that can be called : 

- cron_response : Every 60 seconds
- cron_hourly : Every hours
- cron_daily : One per day (in the morning after 8.0 AM Swiss local time)


To configure them, use the shop URL with the additional parameters on URL : 

- https://www.yourwebsite.com/?cron_response=true 
- https://www.yourwebsite.com/?cron_hourly=true 
- https://www.yourwebsite.com/?cron_daily=true 
