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
        * JsonObject `response`
            * String `response`:
                * Will be `added personal task` if a personal task is successfully added
                * Will be `Added the task!` if a team task is successfully added
                * Will be `missing` if `mTeam` is missing when `mOwner` == `team`
                * Will be `missing` if any of the required parameters are missing
            * String `status`:
                * Will be `success` if a task is successfully added
                * Will be `error` if a task is unsuccessfully added for any reason.

* `/upgradeTask`
    * Short Description: Used for moving tasks from To Do >> In Progress >> Done
    * Accepted methods: `POST`
    * Content-Type: `application/json`
    * Parameters:
        * `mID`
            * A string containing the task ID
        * `uuid`
            * A string containing the user's uuid
    * Response:
        * JsonObject `response`:
            * String `response`:
                * Will be `Successfully upgraded task` if the task is successfully upgraded
                * Will be `You don't own this task!` if the user does not have permission to upgrade the task
                * Will be `missing` if not all the required parameters are missing
            * String `status`:
                * Will be `success` if the task is successfully upgraded
                * Will be `error` if a task is unsuccessfully upgraded for any reason

* `/getTasks`
    * Short Description: Returns a json object with tasks that the user can view
    * Accepted methods: `POST`
    * Content-Type: `application/json`
    * Parameters:
        * `scope`
            * A string containing the scope of the request. `personal` to see tasks owned by the user.
        * `uuid`
            * A string containing the user's uuid
    * Response:
        * JsonObject `response`:
            * String `response`:
                * Will be `success` if tasks are successfully returned
                * Will be `not implemented yet` if `scope` != `personal`
            * String `status`:
                * Will be `success` if tasks are successfully returned
                * Will be `error` if tasks are unsuccessfully return for any reason
* `/upgradeTask`
    * Short Description: Used for moving tasks from To Do >> In Progress >> Done
    * Accepted methods: `POST`
    * Content-Type: `application/json`
    * Parameters:
        * `mID`
            * A string containing the task ID
        * `uuid`
            * A string containing the user's uuid
    * Response:
        * JsonObject `response`:
            * String `response`:
                * Will be `Successfully upgraded task` if the task is successfully upgraded
                * Will be `You don't own this task!` if the user does not have permission to upgrade the task
                * Will be `missing` if not all the required parameters are missing
            * String `status`:
                * Will be `success` if the task is successfully upgraded
                * Will be `error` if a task is unsuccessfully upgraded for any reason* `/upgradeTask`
    * Short Description: Used for moving tasks from To Do >> In Progress >> Done
    * Accepted methods: `POST`
    * Content-Type: `application/json`
    * Parameters:
        * `mID`
            * A string containing the task ID
        * `uuid`
            * A string containing the user's uuid
    * Response:
        * JsonObject `response`:
            * String `response`:
                * Will be `Successfully upgraded task` if the task is successfully upgraded
                * Will be `You don't own this task!` if the user does not have permission to upgrade the task
                * Will be `missing` if not all the required parameters are missing
            * String `status`:
                * Will be `success` if the task is successfully upgraded
                * Will be `error` if a task is unsuccessfully upgraded for any reason
* `/upgradeTask`
    * Short Description: Used for moving tasks from To Do >> In Progress >> Done
    * Accepted methods: `POST`
    * Content-Type: `application/json`
    * Parameters:
        * `mID`
            * A string containing the task ID
        * `uuid`
            * A string containing the user's uuid
    * Response:
        * JsonObject `response`:
            * String `response`:
                * Will be `Successfully upgraded task` if the task is successfully upgraded
                * Will be `You don't own this task!` if the user does not have permission to upgrade the task
                * Will be `missing` if not all the required parameters are missing
            * String `status`:
                * Will be `success` if the task is successfully upgraded
                * Will be `error` if a task is unsuccessfully upgraded for any reason
            * JsonObject `meta`:
                * Boolean `isInitTodo`:
                    * Will be `true` if there are any todo tasks returned in this request
                * Boolean `isInitDoing`:
                    * Will be `true` if there are any in process tasks returned in this request
                * Boolean `isInitDone`:
                    * Will be `true` if there are any done tasks returned in this request
            * Array `tasks`:
                * Description: An array with an undetermined amount of objects. You should loop through the array indices
                * JsonObject `taskInfo`:
                    * String `mTask`
                        * The task title
                    * String `mDescription`
                        * The task description
                    * String `mAssignee`
                        * The user the task is assigned to
                    * String `mDueDate`
                        * The due date for the task
                    * String `mID`
                        * The task's id
                    * String `mTaskStatus`
                        * The task's status (`To Do`, `In Process`, `Done`)