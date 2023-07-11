## Pathways and Pathway Tasks
Within fhirtasker, a `Task` can be one of two things:
1. A `Pathway` - this represents a set of tasks which are carried out for the benefit of a service user. Criteria to be a Pathway are:
    1. **MUST** have a `reasonReference` set - there must have been a reason for this set of tasks coming into existence and hence it should be reference
    2. **MUST** have `for` set - there's no point carrying out a set of tasks if it won't benefit a service user
    3. **MUST NOT** have `owner` set - this is because no one individual is responsible for the whole set of tasks, rather it changes depending on the state of the current sub-task.
2. A `Pathway Task` - this represents a single task which progresses through the Task life cycle set out below. Criteria to be a Pathway Task are:
    1. **MUST** have `owner` set - at any point in time somebody is responsible for this task, no matter what stage of the life cycle it is at (including completed or cancelled)
    2. **MUST** have `requester` set - the person who will carry out the task, should know exactly who requested it

## Lifecycle of a Task
During it's life, a `Pathway Task` can inhabit any of the below states - a `Pathway` has its status calculated by the app based on the status of the current task.
1. Draft
2. Received
3. Accepted / Rejected
4. In Progress
5. Completed / Cancelled