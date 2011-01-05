h2. Feature status: design (do not start coding)

"Due date" and "wait until" date are confusing and difficult to use properly.

h3. Wait until

This will be moved into its own section called "snooze" and is documented with [[Dependencies]]. For the most part, people using due date today probably mean "wait until" and so that will be be the primary way to set a date on a task.

h3. Target date

A new database field in the task table called "targetDate". It will be displayed in the UI exactly where 'due date' is currently shown and will be shown like this:

  @Target date:   12 January  override@

* The 'override' link is very small text and clicking it will cause the "12 January" date to be replaced with a text field for entering an alternative date. That date will be stored in the existing "due date" field.
* Target date will be calculated as follows

```ruby
  def calculateTargetDate
    return (dueDate - estimate) if dueDate != nil
    return task.milestone.date if task.milestone.date != nil
    return nil
```

* A rollover on the target date field will show:
** "From milestone ABC", or
** "Manually overridden"


h1. Phase two

The following features can come after the above is developed.

h2. Estimates

Every task will need to be given an estimate if the user has no assigned one. To do so, add a new field project.default_estimate. Any task without an estimate will be given a default estimate. Note that it is important to see the difference between a real estimate assigned and an estimate given by default, so ideally the never store the default estimate in the task but just get it through the join to project.

h2. User hours

Every user is given a grid of 7 boxes with days of the week. They can type a number (float) in that box to designate the number of hours in that day they expect to work. Holidays and other improvements can come in the future, so write code with that in mind. We need an accessor function like:

  @user.getWorkingHours(date)@

For now, we just translate date to day-of-week but later we may deal with real dates and holidays.

h2. Task target dates

calculateTargetDate can now be improved as follows:

* when weight is recalculated each night, each task is put in order and the task time estimate used to calculate an expected target date for that task unless one is already assigned.

[[http://dl.dropbox.com/u/14832257/jobsworth/target_date.jpg]]