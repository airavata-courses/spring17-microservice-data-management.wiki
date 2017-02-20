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
2. RabbitMQ message broker (currently uses the rabbitmq on gw56, but you can install locally). 
3. Apache Maven
4. Java 8

## Setup

* Create two new databases **CustomerServiceDB** and **OrderServiceDB** in your local database.
```
$ create database CustomerServiceDB;
$ create database OrderServiceDB;
```

* Update the ```persistence.xml``` file at ```src/main/resources``` in both the CustomerService and OrderService projects.
```
<property name="javax.persistence.jdbc.user" value="{username}" />
<property name="javax.persistence.jdbc.password" value="{password}" />
```
> **Please note**: If you have hosted the database on a different server (other than localhost), please update the database url in the ```persistence.xml``` file.
```
<property name="openjpa.ConnectionURL" value="jdbc:mysql://{hostname}:3306/{database}?nullNamePatternMatchesAll=true" />
```

> **Please note**: The current code uses RabbitMQ installed on gw56. If you have installed RabbitMQ locally, then you need to update the ```Constants.java``` file in ```Messaging``` project; located in package ```edu/iu/messaging/service/util```.
```
public static final String AMQP_URI = "amqp://{username}:{password}@{hostname}:{port}/{queue}";
```

## Steps to run
* Clone the ```event-driven``` branch of this repository.
```
$ git clone -b event-driven git@github.com:airavata-courses/spring17-microservice-data-management.git
```

* Start the Customer and Order thrift server(s)
```
$ cd spring17-microservice-data-management   # move inside directory
$ chmod +x start_thrift_server.sh stop_thrift_server.sh test_event_driven.sh   # give execute rights to script files
$ ./start_thrift_server.sh    # start the thrift server for Customer & Order
```
> **Please note**: The above script starts the respective servers. You can find log files for ```CustomerService``` and ```OrderService``` in the ```CustomerService/target/customerservice.log``` and ```OrderService/target/orderservice.log``` files respectively

* Create a new Customer in customer db, which syncs in order db via events (sample output below).
```
$ ./test_event_driven.sh customer
0    [main] INFO  edu.iu.common.client.CommonClient  - Opening transport for Customer
11   [main] INFO  edu.iu.common.client.CommonClient  - Creating customer with ID: 4543311
86   [main] INFO  edu.iu.common.client.CommonClient  - Customer creation request submitted!
86   [main] INFO  edu.iu.common.client.CommonClient  - Closing customer and order transports
```

> **Please note**: This creates a new customer with ID ```4543311``` in the ```Customer``` table of the ```CustomerServiceDB``` database. You can verify that this customer record has been sync'd into the ```Customer``` table of the ```OrderServiceDB``` database as well.

* Create a new Order in order db, which syncs in customer db via events (sample output below)
```
$ ./test_event_driven.sh order
0    [main] INFO  edu.iu.common.client.CommonClient  - Opening transport for Order
13   [main] INFO  edu.iu.common.client.CommonClient  - Getting customer list
173  [main] INFO  edu.iu.common.client.CommonClient  - Creating order with ID: 34856444
255  [main] INFO  edu.iu.common.client.CommonClient  - Order creation request submitted!
255  [main] INFO  edu.iu.common.client.CommonClient  - Closing customer and order transports
```

> **Please note**: This creates a new order with ID ```34856444``` in the ```Orders``` table of the ```OrderServiceDB``` database. You can verify that this order record has been sync'd into the ```Orders``` table of the ```CustomerServiceDB``` database as well.

* Stop the Customer and Order thrift server(s)
```
$ ./stop_thrift_server.sh 
```