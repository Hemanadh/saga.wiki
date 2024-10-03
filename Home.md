Welcome to the saga wiki!

# This project uses Spring Boot and Microservice Architecture to illustrate the Saga Orchestration Pattern with queue based implementation.

http://localhost:8080/swagger-ui/index.html
http://localhost:8080/saga-orchestrator/create-order

Orchestration :
--------------
you can provide any values in body for happy flow where orchestrator will perform order creation, payment and shipping process.

Compensation :
------------

In order to carry out compensation actions appropriately, Provide any one of the value in the name field.

{
  "name": "shippingfailure / paymentfailure / orderfailure",
  "type": "shippingfailure",
  "price": 1000
}

Install Rabbit MQ and MYSQL (H2 can be enabled from yml)

RABBIT MQ INSTALLATION (WINDOWS):
--------------------------------

Download Erlang - https://www.erlang.org/downloads
Download RabbitMQ - https://github.com/rabbitmq/rabbitmq-server/releases - rabbitmq-server-4.0.2.exe [For Windows]

Install both of them
set home path in Environment Variables

Edit System Variable:
New variable : ERLANG_HOME = C:\Program Files\Erlang OTP\erts-15.1
New Path Variable : C:\Program Files\Erlang OTP\erts-15.1\bin
New Path Variable : C:\Program Files\RabbitMQ Server\rabbitmq_server-4.0.2\sbin

Open Command Prompt Run Following commands:
1. erl  --> to verify erl is installed properly, ctrl+c to get out of it
2. rabbitmq-plugins enable rabbitmq_management --> enables rabbit mq management ui
3. rabbitmqctl stop
4. rabbitmqctl start

if 3 and 4 starts throwing any errors

just open run win+R --> services.msc --> find RabbitMQ -> right click stop and start

now you can access the rabbit mq management console -  http://localhost:15672 

user :  guest 
password : guest