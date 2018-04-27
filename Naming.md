Good and consistent naming is important. It improves cohesiveness, aids understanding a

## Project Namespaces
Each project should have a namespace, e.g. "search", "social", "core".

## Services
Service names should follow the following pattern.`service-$PROJECT_NAMESPACE-$NAME` e.g. "service-search-indexer", "service-search-api". The service name should be consistent across package name, github repo name, build job name, docker image, kubernetes resources, docker container and database users etc.

## Private Modules
Private / Internal modules should follow the following pattern. `module-$PROJECT_NAMESPACE-$NAME` e.g. "module-core-canonicalisation". The module name should be consistent across package name, github repo name, build job name etc.

## Open Source Modules
Open source modules should have catchy names

## Queue Names
Work queues should follow the `$WHO:$WHAT:$WHY` convention, e.g. service-search-indexer:review:index
Dead letter queues should follow the `DQL:$WORK_QUEUE or $DLQ:$WHO is a DLQ is shared for multiple service queues
Personal queues a.k.a. spy queues should follow the `SPY:$YOUR_NAME
