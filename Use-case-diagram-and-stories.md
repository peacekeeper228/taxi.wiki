![use cases](https://github.com/peacekeeper228/taxi/blob/main/Use%20case%20(1).png)
### Use case - making order

Actor: Customer, Driver

Prerequisites:

A person may be registered or not. In first case he is not logged into the cab app.
He needs to get from one point to another one.
Main Flow:

1. Login to the app
When a client needs to get from one point to another one, he wants to get there faster. To do this, he registers (enters) the taxi application as a user. The driver, for his part, also registers (enters the application).
2. Creating an order
Then the user creates an order, specifying the necessary parameters – the start and end point of the trip (is it necessary to describe in detail?).
Alternative scenario – the user chooses a taxi class.
3. Acceptance of the order by the driver  
a) Positive scenario <br />
The driver, for his part, accepts the order <br />
b) Negative scenario <br />
The driver rejects the order
4. Order completion
After completing the order, the driver completes the order
5. Order payment
The buyer pays for his order

### Use case - Trip refund

Actor: Customer, customer service

Prerequisites:

A person is registered and logged into the cab app.
Wants to make a refund for a trip that ended unexpectedly.
Main Flow:

1) Person registered as a customer.
2) Customer creates a ticket in customer service.
3) Customer creates a ticket for a refund.
4) Support worker starts working on the ticket.
5) Support worker asks clarifying questions.
6) Customer responds to support worker.
7) Support worker approves the refund.
8) A refund to the customer occurs.
9) The support worker closes the ticket.


Prerequisites:
A person is registered and logged into the cab app.
Wants to make a refund for a trip that successfully ended.
Alternate flow:

1) Person registered as a customer.
2) Customer creates a support ticket.
3) Customer creates a ticket for a refund.
4) Support worker starts working on the request.
5) Support worker asks clarifying questions.
6) Customer responds to support worker.
7) Support worker rejects the return.
8) Support worker closes the ticket.

### Use case - returning forgotten thing

Actor: Customer, Driver, Support worker

Prerequisites:

A person is registered but not logged into the cab app.
He needs to return thing he forgot in the previous trip.
Main Flow:

1. Login to the app
When a customer needs to return a forgotten item in a previous taxi order, he uses the support service. To do this, he registers (enters) the taxi application as a user. The driver, for his part, also registers (enters the application).
2. Creating a ticket
The user creates a ticket with a description of the problem. A support employee contacts him and clarifies all the necessary details. The user responds to him.
3. Ticket refinement
A support employee contacts the driver and clarifies all the necessary details from him.
4. Item return control
The service employee, contacting the client and the driver alternately, controls the transfer of the item, after which he closes the ticket

### Use case - Adding driver's car
Acting Person: Driver, Customer Service

Prerequisites:

A person is registered and logged into the cab app.
Wants to register his new car.
Main Flow:

1) Person registered as a driver.
2) Driver creates a ticket in customer service.
3) Driver creates a ticket to add a car.
4) Support worker starts working on the ticket.
5) Support worker contacts driver for clarification.
6) Driver responds to support worker.
7) The support worker approves the addition of the car.
8) The car is added to the system with a link to the driver.
9) The support worker closes the ticket.


Prerequisites:
A person is registered and logged into the cab app.
Wants to register his new car, but does so incorrectly.
Alternate flow:

1) Person registered as a driver.
2) Driver creates a ticket in the helpdesk.
3) Driver creates a ticket to add a car.
4) Support worker starts working on the ticket.
5) Support worker contacts driver for clarification.
6) Driver responds to support worker.
7) Support worker denies adding the car.
8) Support worker closes the ticket.
