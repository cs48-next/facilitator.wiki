## System Architecture Investigation

### Monolithic vs Microservices

Depending on what our application requirements and complexity are we should choose between:

* monolithic architecture web apps that will be launched as a unique piece of software. This is a good way to simplify:

* * the way to do the testing (Selenium could be an option).
* * the deployment would only need an already packaged application to work
* * And of course it is easier to develop since we would not need to syncronize every service with each other.

* microservices architecture