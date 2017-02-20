# Event-Driven Database Replication: Steps to run prototype
Please follow the following steps to run the prototype for event-driven database replication in a microservices architecture. The prototype contains the following components:

**Microservices**
* Customer Microservice - updates the customer table only
* Order Microservice - updates the order table only

**Databases**
* CustomerServiceDB - Customer & Order tables
* OrderServiceDB - Customer & Order tables

**Client**
* CommonClient - Uses the Thrift APIs to use microservices to test different scenarios.

## Pre-requisites

1. MySQL server database
2. RabbitMQ message broker

## Setup

* Create two new databases **CustomerServiceDB** and **OrderServiceDB** in your local database.
```
$ create database CustomerServiceDB;
$ create database OrderServiceDB;
```

* Update the _persistence.xml_ file at _src/main/resources_ in both the CustomerService and OrderService projects.
```
<property name="javax.persistence.jdbc.user" value="{username}" />
<property name="javax.persistence.jdbc.password" value="{password}" />
```
> **Please note**: If you have hosted the database on a different server (other than localhost), please update the database url in the _persistence.xml_ file.
```
<property name="openjpa.ConnectionURL" value="jdbc:mysql://{hostname}:3306/{database}?nullNamePatternMatchesAll=true" />
```

## Steps to run

* Start the Customer and Order thrift server
```
$ java CustomerServiceThriftServer
1303 [main] INFO  edu.iu.customer.service.server.CustomerServiceThriftServer  - Starting thrift server for CustomerService
1303 [Thread-0] INFO  edu.iu.customer.service.server.CustomerServiceThriftServer  - CustomerService SimpleServer Listening to port 9091

$ java OrderServiceThriftServer
1088 [main] INFO  edu.iu.order.service.server.OrderServiceThriftServer  - Starting thrift server for OrderService
1088 [Thread-0] INFO  edu.iu.order.service.server.OrderServiceThriftServer  - OrderService SimpleServer Listening to port 9090
```

* Create a new Customer in customer db, and sync in order db
Uncomment the **createCustomer()** and comment the **createOrder()** method call in CommonClient.java.
```
// create customer test
createCustomer(customerClient);
			
// create order test
//createOrder(orderClient, customerClient);
```

Then run the CommonClient file. This will create a new customer in the **Customer** table in CustomerServiceDB database. This will also create a new customer in the **Customer** table in OrderServiceDB database. 

* Create a new Order in order db, and sync in customer db
Uncomment the **createOrder()** and comment the **createCustomer()** method call in CommonClient.java.
```
// create customer test
//createCustomer(customerClient);
			
// create order test
createOrder(orderClient, customerClient);
```

Then run the CommonClient file. This will create a new order in the **Order** table in OrderServiceDB database. This will also create a new order in the **Order** table in CustomerServiceDB database.