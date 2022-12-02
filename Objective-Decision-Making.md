## The Process
1. [State the problem](#state-the-problem)
1. [Engage the other stakeholders](#engage-the-other-stakeholders)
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

### Engage the other stakeholders

Making a good decision usually requires considering the perspective of other people. Identify the key stakeholders and involve them in the processes. e.g.

- Head of Platform
- Head of SRE
- Heads of Engineering
- Lead Engineers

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

 - Features
   - Timed message expiry
   - Capped redelivery
   - Max message size
   - Message filtering
   - Message validation
   - Message deduplication
   - Guaranteed ordering
   - Delayed delivery
 - Cost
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

Weight the importance of each acceptance criteria in relation to each other by created a matrix for each top level criteria. So if `Message filtering` was 20 times as important as `Timed message expiry` it would be weighted `2` but if it were only half as important it would be weighted `1/2`. For example

#### Features 
|                       | Timed message expiry | Capped redelivery | Max message size | Message filtering | Message validation | Message deduplication | Guaranteed ordering | Delayed delivery |
| --------------------- | :------------------: | :---------------: | :--------------: | :---------------: | :----------------: | :-------------------: | :-----------------: | :--------------: |
| Timed message expiry  |          1           |        1/5        |       1/5        |       1/20        |         10         |          10           |         100         |        2         |
| Capped redelivery     |          5           |         1         |       5/3        |        1/4        |         50         |          50           |         500         |        10        |
| Max message size      |          3           |        3/5        |        1         |       3/20        |         30         |          30           |         300         |        6         |
| Message filtering     |          20          |         4         |       20/3       |         1         |        200         |          200          |        2000         |        40        |
| Message validation    |         1/10         |       1/50        |       1/50       |       1/200       |         1          |           1           |        1/10         |       1/5        |
| Message deduplication |         1/10         |       1/50        |       1/50       |       1/200       |         1          |           1           |        1/10         |       1/5        |
| Guaranteed ordering   |        1/100         |       1/500       |      1/500       |      1/2000       |        1/10        |         1/10          |          1          |       1/50       |
| Delayed delivery      |         1/2          |       1/10        |       1/10       |       1/40        |         5          |           5           |         50          |        1         |

Next calculate the geometric mean for each criteria by multiplying the column values and calculating the N<sup>th</sup> root where N is the number of criteria. For example

