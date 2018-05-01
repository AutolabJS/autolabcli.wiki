We are following an event-based approach for communication of controller with input, output and the model

The general body of an event is as follows-
```Javascript
{
    name: 'event_name',
    details: {
      datail1: 'datail1_value',
      detail2: 'detail2_value',
      ...
    }
}
```

## Init Command

* The controller of init first sends an event to the output for welcome message -
```Javascript
initOutput.sendOutput({
    name: 'welcome'
});
```
* Then the controller gets input from init/input and send another event to the output to indicate that the authentication process has started.
```Javascript
initOutput.sendOutput({
    name: 'authentication_started'
});
```
* The model, after fetching the private token from the gitlab server, sends it to the controller along with the status of the task.
```
| status code | status detail |
-------------------------------
| 200         | success       |
| 401         | unauthorized  |
|   4         | no connection |
```
 * After getting the status from the model, the controller send an event to the the output to indicate that the authentication has ended along with the status from the model.
```Javascript
initOutput.sendOutput({
    name: 'authentication_ended',
    details: {
      ...status
    }
  });
```
The above code uses the spread operator of ES6.


## Exit Command

* The controller of exit sends an event to the output when the model has successfully logged out -
```Javascript
initOutput.sendOutput({
    name: 'logout_success'
});
```

## Prefs Command
