There are many features planned for Easy-Profiler.

We have a roadmap to increase the number of databases supported and add new features.

## Supported Databases

* [x] SQL Server
* [x] PostgreSQL
* [x] MariaDb
* [x] MySQL
* [x] MongoDB
* [ ] Firebird
* [ ] Oracle
* [ ] SQLite

***

## Report Module
Easy-Profiler stores all records on its own databae scheme.
Thus, a report can be presented from these data.
Currently Use reports using the EasyProfilerBaseService object.
However, these reports must be triggered by the developer.
The report module will be recurring.

For Example;
* [x] Most requested endpoint
* [x] Slowest endpoint
* [x] Highest endpoint
* [ ] Total Read count
* [ ] Total insert count
* [ ] Total update count
* [ ] Total delete count

*** 
## Notification Module
It is the module to be used for reporting the generated reports and some limits.

### Limits
For Example; Send a notification if there is a query lasting more than 10 seconds.

### Channels
* [ ] Slack
* [ ] Microsoft Teams
* [ ] Sms
* [ ] Email
* [ ] Push Notification
* [ ] RabbitMQ event
* [ ] Kafka event
* [ ] Amazon SQS event
* [ ] Azure Service Bus
* [ ] Web Hook

***

## Dashboard
* [ ] Real-time application performance watch with dashboard.
* [ ] Define limit with dashboard.
* [ ] Get report with dashboard.