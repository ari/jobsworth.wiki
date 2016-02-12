Currently status is just another task attribute without any special meaning. We propose to promote that attribute to the following schema:

## Schema

[ workflow_model ]
name
id
-> projects (many to many join)

[ status_type ]
id
name
-> workflow_model (many to many join so they can be reused for several workflows) 
isEstimatable (boolean)

[ task_estimate ]
-> task
-> status_type
-> work_estimate (minutes?)

[ project_default_estimate ]
-> project
-> status_type
-> work_estimate (minutes?)

[ task ]
-> current_status (status_type)

[ work_log ]
-> status (status_type)

[ milestone_status ]
-> milestone
-> status_type
start_date
end_date

## Migration

Any existing task attribute type named "status" should be migrated to the new schema. One Workflow model should be created called "default" which contains all the status attributes. Any existing task_estimate should be attached to the status_type called "development" if there is one, or just the first status_type if there isn't. We'll also attach all work_log to that same status.


## Project edit UI

* A dropdown for "Workflow model"
* The default estimate will now need to be per status_type. The default value for this should just be 0.


### Switching workflow models

If you change the workflow model for a project, we might not have the same status_types. We need to have a UI to handle how to migrate existing worklogs, estimates and tasks to the new model.

## Task edit UI

Currently we have one estimate field per task. Now we'll be needing one per status_type where isEstimatable is true.

## Task list UI

When displaying the estimate in any other part of the UI (such as the task list) we should display only the component of the estimate valid for the current status of that task.

## Work log

When logging work time, we need to track which status that time was logged against. This will then be displayed grouped in the UI. Rather than grouping by user (as currently) we group only by status.

## Milestone dates

Currently milestones have a start and end date. We'll move those attributes from the milestone to the milestone_status join table so that each status can have its own start and end dates. There is no need to perform validation to ensure they don't overlap and some statuses can have no dates at all, or just one date.