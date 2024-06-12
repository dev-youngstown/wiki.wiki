# Best practices for infrastructure design

All infrastructure should be built as ephemeral microservices. This means that the only place state lives is in our databases, and not on our worker servers. This allows us to scale horizontally.

See https://12factor.net/ for good best practices

# Best practices for RESTful API design

All APIs we build should be as "RESTful" as possible. This means we treat all backend entities as resources to create, read, update, and delete.

See https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design for good best practices