# Example: Customer & Order Microservices

![event-driven-architecture](https://iu.box.com/shared/static/1iku4391qis47epljric6zidcj7c179q.png =100x20)

## Architecture explained
The components in the architecture:
* CustomerService - Responsible for maintaining the CustomerServiceDB database. Processes the ```createCustomer``` request by creating a new record in the Customer table.
* OrderService - Responsible for maintaining the OrderServiceDB database. Processes the ```createOrder``` request by creating a new record in the Orders table.
* CommonClient - A thrift client which is used to submit the ```createCustomer``` and ```createOrder``` calls to the CustomerService and OrderService respt.
* MessageBroker - A channel to communicate events between the CustomerService and OrderService.

## How does this work?
Taking the figure above as reference, a simple db replication scenario would be as follows:

1. The user submits a request to create customer via the CommonClient.
2. The CommonClient uses the Thrift interface to make a ```createCustomer``` request to the CustomerService.
3. The CustomerService creates a new customer record in the Customer table of the CustomerServiceDB database.
4. The CustomerService then publishes an event on the MessageBroker channel, to a topic which the OrderService is subscribed to.
5. The OrderService receives this event and creates the same customer record in the Customer table of the OrderServiceDB database.

The functionality is similar for the ```createOrder``` call made to the OrderService.

## Functional Prototype
Please visit this wiki page for more details : [LINK](https://github.com/airavata-courses/spring17-microservice-data-management/wiki/Event-Driven-DB:-Steps-to-Run-Prototype)

## Conclusion
It is early to conclude which solution is the best, because of two reasons:
* We have just evaluated the event-driven approach, and not the 2-phase commit.
* None of these will be **THE SOLUTION** for the generic problem of data management for microservices. It ultimately depends on the specifics of what you can compromise from CAP.

We will also need to perform some kind of load testing to see how well the event-driven approach syncs when it has received say 100 requests. Similarly, see how long it takes for the 2-phase commit approach to cope under similar circumstances. I am in the favor of **eventual consistency**, and hence favor the event-driven approach, which guarantees eventual consistency.