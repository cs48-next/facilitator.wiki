## System Architecture Investigation

### Monolithic vs Microservices

Depending on what our application requirements and complexity are we should choose between:

* Monolithic architecture web apps that will be launched as a unique piece of software. This is a good way to simplify:

* * the way to do the testing (Selenium could be an option).
* * the deployment would only need an already packaged application to work
* * And of course it is easier to develop since we would not need to synchronize every service with each other.

* In contrast, a microservices architecture decomposes the development into sets of services bringing the following benefits:

* * It enables each service to be developed independently by a team that is focused on that service.
* * The technologies for each of the service are independent of each other, giving us more flexibility of choice
* * Technologies chosen at the start of the project do not seem to be an obstacle for further changes.

***

References: https://articles.microservices.com/monolithic-vs-microservices-architecture-5c4848858f59