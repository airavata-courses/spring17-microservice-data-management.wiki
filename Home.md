# Data management for Micro-services

_Welcome to the wiki for discussions related to **distributed data management**!_

The goal of this project is to explore possible ways to manage data across micro-services. The outcome would eventually be applied to address possible enhancements in Aapche Airavata. Having said that we shall try to keep this as generic as possible. This will eventually lead to find best possible way to manage data across different micro-services without compromising any of the key attributes of micro-service. 

The whole purpose of the micro-service architecture is separation of concerns and independence. The key here is to make your service independent of surrounding but,  
* How?
* Can micro-service have its private database?
* If so, what if micro-services working together need to share data?
* Is it a good idea to allow micro-service query data from other than its private database?
* Can we maintain such data in shared database?

## Possible Challenges   
All the problems stated above can be addressed by maintaining everything in one database. But certainly it is not a good idea considering maintainability and portability of both database and micro-service. Micro-service should be responsible to maintain only required data. But as we think through, it would lead to a data sharing problem. If one micro-service requires data created by other, it would need to make either direct remote database call or CPI call to a micro-service who owns that data. But again here micro-service is depending on other services for its own existence, if any of these is not available micro-service would fail to process request.

## Potential Solutions 
There are a few different ways to keep a service’s persistent data private and yet support sharing.
* 2-Phase commits 
* Event driven data replication: [Reference](https://github.com/airavata-courses/spring17-microservice-data-management/wiki/An-Event-Driven-Architecture-Explained).

Each has its own pros and cons, one need to take wise decision based on business need and considering different aspects of [CAP](https://en.wikipedia.org/wiki/CAP_theorem).

