The architecture proposes a micro-service oriented architecture implementation with multiple autonomous micro-services which means each owning its own data/DB and implementing using simple data-driven design and Domain-driven design using CQRS pattern using HTTP as communication protocol and asynchronous communication using event bus (e.g RebbitMQ/NServicebus)

* API Gateway
* Identity Server
* Internal Services
  - Contact service
  - Note service
  - Event service

![](https://github.com/nibro7778/mydiary/blob/master/doc/architecturedesign.PNG)

### Internal architecture
#### Contact service
This micro service contains a set of APIs which are used for managing personal contacts. Contact details are address, email, phone number, etc. Contact service uses Domain Driven Design and We have used SQL Server as back end database

#### Note services
Note-taking service. you can note whatever's in your mind just for your future reference. you can connect each note with your contact and event

#### Event service
Managing your events like small meetups with date time. you can connect your event service with contact and note service.