The architecture proposes a microservice oriented architecture implementation with multiple autonomous microservices which means each owning its own data/DB and implementing using simple data-driven design and Domain-driven design using CQRS pattern using HTTP as communication protocol and asynchronous communication using event bus (e.g RebbitMQ/NServicebus)

* API Gateway
* Identity Server
* Internal Services
  - Contact service
  - Note service
  - Event service

### Internal architecture
#### Contact service
This microservice contains a set of APIs which are used for managing personal contacts. Contact details are address, email, phone number, etc. Contact service uses Domain Driven Desing using the CQRS pattern. We have used SQL Server database

#### Note services
Note-taking service. you can note whatever's in your mind just for your future reference. you can connect each note with your contact and event

#### Event service
Managing your events like small meetups with date time. you can connect your event service with contact and note service.