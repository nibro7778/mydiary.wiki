The architecture proposes a microservice oriented architecture implementation with multiple autonomous microservices which means each owning its own data/DB and implementing using simple data-driven design and Domain-driven design using CQRS pattern using HTTP as communication protocol and asynchronous communication using event bus (RebbitMQ)

* API Gateway
* Identity Server
* Internal Services
  - Contact service
  - Note service
  - Event service