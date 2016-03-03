* `/newTask`
    * Short Description: Used to create new tasks
    * Accepted methods: `POST`
    * Content-Type: `application/json`
    * Parameters:
        * `uuid`
            * A string containing the user's uuid. Will be checked to see if it's a valid uuid with BAuth.
        * `mTask`
            * A string containing the new task's title.
        * `mDescription`
            * A string containing the new task's description
        * `mDueDate`
            * A string containing the new task's due date (in the format of SimpleDateFormat)
        * `mOwner`
            * A string containing the intended owner of the task. Should be `personal` if the user is supposed to own the task, or `team` if a team is supposed to own the task
        * `mTeam` (Optional)
            * A String containing the team ID of the task owner, only required when `mOwner` == `team`
    * Response: