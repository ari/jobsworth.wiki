Currently task estimates can be a problem when a task is to be worked on by multiple users. For example, task planning, development, testing and documentation might each be done by a different user. However only some of these will be included in the task estimate and some may not contribute to the milestone end-date calculation.

When a user logs time, they have to choose which work type to log time against. In order to preserve our quick "save and log..." option the system could remember that last used work type.

We have several solutions to handling milestone end dates

1. Have one date per work type. So a milestone might have an end for development and an end for testing
1. Flag which work types contribute toward the milestone end. Only those work types count for estimate and time spent. Other work types are effectively outside the 'critical path' to the end of the milestone.

### Design questions

Do we use the existing custom attribute for worklog, or do we need a specialised field for this concept?