**Task queues is our response to question "What should I do next?"**

Every task is given a 'weight'.
Then there is a formula in the system which calculates the weight like this:
  weight = someformula(task) + weight_adjustment
This is hardest part to develop. Formula can include SLA, due date, estimate, task's age, severity, priority, dependencies.
We should have more people to find good formula. At leas we need to ask 10 managers: "How you rate importance of task by its attributes?"
Task weight will be recalculated each night. Also we can create trigger to recalculate weight when task with SLA is created/updated.

**Schema**

Add two fields to 'tasks' table: 'weight' and 'weight_adjustment'

**User interface**

Simple widget, list of 5 tasks.
Each element is link to task, work via ajax on tasks/list.
Each element show task name, project, due date, task users, maybe customer?
Widget can be placed on Tasks page below the triggers panel or on Overview page.

*Important*: this is standalone widget. It should be available on empty page, even without layout/menu.  
Very, very minimalistic just five links with minimal info about tasks.

*Benefits of standalone minimalistic widget*:

* Very fast page. User shouldn't wait until task list, filters, tags, menu, last task, etc. is loaded.

* Low cognitive load. User should be concentrated on what to do next.

* Integration with other services. I would be happy to have it integrated with Gmail and iGoogle.

* Easy to create mobile version. To be clear, list of 5 tasks on page without any other content is ready for mobile from the box.