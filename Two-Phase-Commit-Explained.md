## Architecture:
Consider the same architecture as that of the Event-driven approach. We have an Order Service and a Customer Service with their respective databases. But instead of the Message Broker to communicate the events between the two services, we will talk about the Two-phase commit approach.

## Mechanism:
![two-phase-commit](http://www.yusufaytas.com/wp-content/uploads/2012/10/2PhaseCommit.png =100x20)

## Architecture explained