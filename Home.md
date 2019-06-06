# Welcome to the easy-icm-runner wiki!

The purpose of this project is to simplify calling IBM ICM v10 APIs to run and monitor Scheduler tasks in ICM.
Please visit the complete API page for more details: https://developer.ibm.com/api/view/id-689:title-Incentive_Compensation_Management

## The API Calls and functions that are implemented

All the functions below return a list of 4 objects:

**status**; an integer representing success or failure; 1 = success, 0 = failure.

**message**; a string with a short message describing the result of the call.

**value**; a string with the resulting value of the call if available.

**request**; the json value returned by the call if available.

***

**Example:**

A list 'res'  and a request 'req' will have the following values from a successful get_token call:

    res["status"] = 1
    res["message"] = "Token obtained successfully."
    res["value"] = req.json()["token"]
    res["request"] = req.json()

***

### 1. get_token(username, password)

Gets a token and sets it as a global variable to use within the rest of your code. The function accepts a username and a password.

_Tip: Set an app level username and password in ICM with admin rights and open a ticket with IBM to disable password expiry for this username._

### 2. get_process_id(model_name, process_name)

You can only run a Scheduler task using its ID. get_process_id will go through all the top level Folders (process names) in the model's Scheduler and will return the ID of the first matching Folder name.

### 3. run_process_by_id(model_name, process_id)

The function will schedule any process to run immediately using its process ID. The call will fail if a global action is already running as when using the admin portal in ICM.

### 4. run_process_by_name(model_name, process_name)

The function will use get_process_id() to get the ID of the first matching top level Folder name and then run_process_by_id() to schedule it to run immediately. The call will fail if a global action is already running as when using the admin portal in ICM.

### 5. get_live_activity_status(model_name, activity_id)

A process that's running will have an activity ID. You can use this function to return the status of that activity ID. The activity ID is returned from the run_process_by_name() or run_process_by_id() functions in the 'value' of the result of the call.

### 6. get_all_completed_activities(model_name)

Use this function to get a list of all completed activities in ICM with their details. This is a copy of what you will see on the Activities screen in ICM in the admin portal.

### 7. get_activity_status(model_name, activity_id)

This function returns the status of an activity using its ID from the list of completed activities.

### 8. monitor_activity(model_name, activity_id, interval_mins)

Use this function to monitor the activity of a scheduled task over a set interval. The function will look for the activity in the list of live activities until it's is completed and will keep doing so over the specified interval. The result will either be a '1' for success or '0' for failure and can be used to trigger another action based based on the result.

