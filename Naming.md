Good and consistent naming is important. It improves coherence and cohesiveness. Good naming is also hard, which in itself is good. To come up with a distinct and meaningful name you have to think about responsibilities. Many things need names...

### Abbreviations
Be suspicious of abbreviations. Industry standard abbreviations like `UTC` are fine. Company standard abbreviations are also usually OK. Defacto standard language / framework abbreviations like `cb` for callback are also OK, providing they will be understood by new developers. Any other abbreviations are likely to cause confusion, and increase cognitive load.

### Class Names
Be suspicious of class names ending in "er" and "or". A `ResilientConnectionPool` is a far more meaningful name than a `ConnectionManager`. A `toExternalFormat` method on the `Job` class will not break encapsulation, whereas a `JobTransformer` will have to interrogate the job for all of it private data.

### File Names
When not mandated by the language, consistency is still a good thing. In languages like JavaScript where files can be required or imported, and assigned to variables it's clearer to keep the variable name and filename as consistent as possible.

### Microservice Names
Microservices have increased the number of applications we are likely to work on from a handful to a few hundred. Adopting a hierarchical naming strategy (e.g. service-namespace-name) helps reduce conflicts, identifies service responsibilities and likely maintainers. The downside of a hierarchical naming strategy is that project names become tedious and long. Abbreviating risks compromising coherence. There's no right answer. Find a balance and be consistent with it.