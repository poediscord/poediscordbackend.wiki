# Tracking performed actions
Whenever the backend receives a task/action we will do two things:
1. Pass the given params to the appropriate methods
2. Fire a tracking message that extends a basic tracking message

This allows us to easily track tasks/actions that were performed. Depending on needed filters the basic tracking message could contain a type (e.g. action/status-change/triggers) to facilitate easier filtering through activity logs. 

## Basic Tracking entity
- *source*
- *type*: action/status/trigger - to categorize tracked data
- *payload*: tbd what kind of data needs to be logged, could be a string or a complex type

The entity could then be extended if needed via subclassing and still allows easy retrieval and filtering of performed actions