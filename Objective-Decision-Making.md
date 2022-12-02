## The Process
1. [State the problem](#state-the-problem)
1. [Define the qualification criteria](#define-the-qualification-criteria)
1. [Define the selection criteria](#define-the-selection-criteria)
1. [Weight the selection criteria](#weight-the-selection-criteria)
1. List the candidate solutions
1. List the excluded solutions (if any)
1. Qualify the candidate solutions against the criteria
1. Rate the candidate solutions against the selection criteria
1. Rank the candidate solutions to determine the best

### State the problem

A clear description of the problem, and the benefits expected by solving it, e.g.

> We need a general purpose message broker to support an event driven architecture that will improve decoupling, reliability and performance.

### Define the qualification criteria

Qualify out solutions early by defining a set of qualification (yes/no) criteria. For example

 - Must be compatible with Node.js and .Net
 - Must be configurable (including queues & topics) via Terraform
 - Must offer at-least-once message delivery
 - Must offer dead letter queues
 - Must support broadcast to multiple consumers
 - Must support local testing and development
 - Must operate in AWS
 - Must integrate with Datadog
 - Must support secure messages while in transport

### Define the selection criteria

Define a set of criteria that will be used to compare the relative merits of each candidate solution. If there are many, organise them into a hierarchy. For example

 - Cost
   - License Cost
   - Operating Cost
   - Memory efficiency
   - CPU efficiency
   - Network efficiency
 - Features
   - Timed message expiry
   - Capped redelivery
   - Max message size
   - Message filtering
 - Performance
   - Message throughput   
 - Support Experience
   - Documentation qualify
   - Issue responsiveness
   - Community engagement
   - Release frequency
   - Ease of configuration / deployment
   - Depth of observability
 - Developer Experience
   - Learning curve
   - API Simplicity
   - Quality of client libraries
   - Local setup

### Weight the selection criteria

Weight the importance of each acceptance criteria in relation to each other by created a set of matrices.

| 



