#### Naming
* Be suspicious of non-standard abbreviations

#### Comments
* Be suspicious of commenting code

#### Logging
* Emit log events instead of using a logging library directly
* Subscribe a logger library to the log events
* Log using json when running in a production environment
* Suppress logging of everything except unexpected errors in tests

#### HTTP Requests
* Append a service specific tracer id to the `x-tracer-ids` header
* Set a connection and overall timeout
* Alert on unusually slow requests

#### Coding Style
* Use the engineering code style

#### Testing
* Mocha for server side testing

#### HTTP APIs
* Public api paths should start with `/api`
* Internal api paths should start with `/internal/api`
* Be suspicious of non text based APIs
* Allow the platform to set default caching headers
* Allow the platform to enforces XSRF checks
* 400 requests without an `x-tracer-ids` header
* Use POST when the URL could exceed max length

#### Messaging
* Name queues using `who`, `what`, `why`
* Name routing keys using `who`, `what`

