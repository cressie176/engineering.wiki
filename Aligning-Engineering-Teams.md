Aligning engineering teams is hard. Teams need autonomy to innovate, however, when squads work in isolation they can't benefit from each other's experience and lose a valuable opportunity to learn. Furthermore, the code will lack consistency, increasing the learning curve when services or engineers move between teams. Consistency also helps keep CI/CD pipelines and use of shared infrastructure simple. We therefore need to find a balance between autonomy and consistency.

This is where tech standards come in. By having opening up discussions around standards, we leverage the first hand experience of our engineering team, and provide a learning opportunity for everyone. By capturing the discussion, we can challenge the status quo when new technology becomes viable or when our context changes. We can also reduce the risk of moving to a new technology which does not satisfy the key selection criteria previously identified.

![Standards](https://imgs.xkcd.com/comics/standards.png)

### Alternative Approaches
An alternative approach to tech standards is a [tech radar](https://www.thoughtworks.com/en-gb/radar). These are great for consultancies like Thoughtworks, who are involved in multiple projects for multiple clients, however they are less practical for organisations with an internal engineering department. For example, you probably wouldn't want to trial a cutting edge technology in the same department multiple times, because of the high chance of failure, hence using a Technology Radar to signal what technologies were pre-approved for trial would be detrimental for a single organisation.

Another approach is to create Chapters as per [the Spotify model](https://www.atlassian.com/agile/agile-at-scale/spotify). This can work well where a tribe is focused on one particular type of technology (e.g. mobile or web), but still leads to silos and inconsistency when tribes work with the same types of technology. 

### When should teams standardise?
We need to protect autonomy, so teams should only standardise when it is worthwhile to do so. An example would be selecting a general purpose message broker. There are several candidates (RabbitMQ, ActiveMQ, SNS/SQS, ~Kafka~<sup>[*](#user-content-kafka)</sup> and EventBridge to name but a few). Adopting multiple brokers would significantly increase our infrastructure complexity, incur a learning curve and would limit the interoperability of our services. Hence standardising on a general purpose message broker is worthwhile.

Other factors to consider when deciding to standardise is how painful a decision is to undo. Signing up to a commercial license, or re-writing multiple services is likely to be expensive, time consuming and complex, hence taking the time to formulate and agree a standard is likely to be worthwhile. In contrast, swapping out one unit testing library for another can be done on a service by service basis, as time allows, with little or no co-ordination between squads and repositories. The learning curve required to move from one unit testing framework to another is typically small too. Hence standardising on a unit testing library is less worthwhile, although still potentially beneficial since not all unit testing libraries are created equal.

<a name="kafka"><sup>*</sup></a>Kafka is [not actually a general purpose message broker](https://aws.amazon.com/compare/the-difference-between-rabbitmq-and-kafka/#:~:text=RabbitMQ%20is%20a%20general%2Dpurpose%20message%20broker%20that%20prioritizes%20end%2Dto%2Dend%20message%20delivery.%20Kafka%20is%20a%20distributed%20event%20streaming%20platform%20that%20supports%20the%20real%2Dtime%20exchange%20of%20continuous%20big%20data.), but is frequently misunderstood to be one.

### What process should teams follow?
I recommended tracking standards using something similar to GitHub issues in a dedicated repository. These offer good discussion capability, can reference external documents and be tracked with tags and a basic workflow. An example process is therefore...

1. Search for an existing tech standard
2. Sanity check your proposal with a respected team member
3. Create an issue
4. Invite discussion from anyone you know has interest or experience
5. Summarise the discussion and outcome in a conclusion
6. Adopt or Reject the standard

The author of the tech standard, is responsible for driving it. Standards which have not been agreed and lack activity should be closed.

### What makes a good tech standard proposal?

In practice there tends to be two types of discussion

1. Standardise our approach to X?
   - e.g. Standardise our approach to Unit Testing
3. What is the best practice for doing Y?
   - e.g. What is the best practice for using PostgreSQL?

The former tends to lead to a more concise discussion and outcome, the latter tends to be more open ended, but still valuable. Either way, a good tech standard will have the following sections...

#### A clear problem statement
A good tech standard will start with a clear problem statement, which includes a description of the author's context. 

#### Candidate solutions
Next, a good tech standard will present an initial set of candidate solutions, which may evolve as the standard is discussed. The list may also include common solutions the author does not believe are appropriate, and the reasons why.

#### Decision criteria
In addition, a good tech standard will propose an initial set of key decision criteria. As with the set of candidate solutions, these may evolve as the standard is discussed, and include a set of common decision criteria which the author believes are non important for this context.

#### Evaluation
A good tech standard will objectively evaluate the potential candidates against the decision criteria.

#### A conclusion
Finally, a good tech standard will have a conclusion summarising the discussion and stating the outcome.

### What makes a bad tech standard proposal?
Common mistakes are: 

1. Not making the effort to write a good standard
2. Having a problem statement that is too broad, and so will never reach agreement
3. Having a problem statement that is too narrow
4. Proposing a standard that nobody else cares about
5. Making an appeal to authority (e.g. AWS say it's best practice)
6. Neglecting to evaluate solutions in relation to the organisations context 

### Who can contribute to a tech standard?
The more engineers feel they are (or can be) part of the process, the more likely they are to willingly adopt a standard, hence all engineers should be allowed to contribute.

### Who decides?
Ideally the decision process will be collaborative between engineers of all experience levels, however the technical leaders in the field should be responsible for the final decision.

### What if agreement cannot be reached?
Sometimes consensus cannot be reached. This is OK. If possible the standard should at least limit the number of potential solutions, excluding those which were found inappropriate, and providing guidance on when one acceptable solution might be preferable to another. If standardisation is important the fields technical leaders should make the decision.

### Workflow
You can track the status of a tech standard from the GitHub label

| Label       | Meaning  |
|-------------|----------|
| Proposed    | The standard has been proposed and is under consideration |
| Adopted     | The proposed standard was adopted. Teams are expected to adhere to it in future |
| Migrate     | In addition to being adopted, engineering teams must make existing services compliant retrospectively |
| Rejected    | The proposed standard was rejected, but may still contain useful information |
| Free Rein   | We have made a conscious decision not to standardise. Feel free to do your own thing | 
| Deprecated  | A previously adopted standard has been deprecated. It may be superseded by newer standard |

