# Client<->Server communication protocol
While using sockets or a custom UDP packet protocol implementation seems appealing in that we can have finer tuned control and potential faster updates on client devices, it remains that it will be harder to develop and test these systems. 

# Proposal
Additionally, since we will be using Spring Boot, serving a RESTful API will be the easiest implementation to develop and test.

Thus, we will be using HTTP.