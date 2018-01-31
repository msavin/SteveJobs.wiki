## Jobs.register

This function allows you to define your background jobs. Whenever a job is called to run, it will run the function that you describe. If you have a job scheduled at a future date, but the job code changes before that, the scheduled job will run with the latest code.

```javascript
Jobs.register({
    "sendReminder": function (to, message) {
        var self = this;

        var call = HTTP.put("http://www.mocky.io/v2/5a58d79c2d00006a29d2e66a/?mocky-delay=2000ms", {
            to: to,
            message: message
        })

        if (call.statusCode === 200) {
            self.success(call);
            return;
        } else {
            self.failure(call);
            return;
        }

        var cantTouchThis = "$99999999999"
    }
});
```

Each function is binded with a set of operators to give you maximum control over how your job runs: 
 - `this.doc()` - access job document
 - `this.set(key, value)` - set a persistent key/value pair
 - `this.get(key)` - get a persistent value from key
 - `this.success(result)` - tell the queue the job is completed, and attach an optional result
 - `this.failure(result)` - tell the queue the job failed, and attach an optional result
 - `this.reschedule(config)` - tell the queue to schedule the job for a future date

Each job must be resolved with success, failure, or reschedule, otherwise it will loop infinitely. After your mark your job, its probably a good idea to put a return statement somewhere.