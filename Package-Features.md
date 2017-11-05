For edge cases where the simple API does not cut it, Steve Jobs provides more advanced options. 

## Jobs.config

Steve Jobs comes pre-configured. However, you can tweak that configuration:

```javascript
Jobs.configure({
    autoStart: true,              
    timer: 5 * 1000,              
    startupDelay: 5 * 1000        
    activityDelay: 5 * 60 * 1000, 
})
```

The values you see in the configure object are default values.

### Properties
- `autoStart` tells the queue to start automatically. 
- `timer` tells the package how often to poll the database for new jobs
- `startupDelay` tells the package how soon the package should run after the server starts up
- `activityDelay` tells the package how long the queue can go inactive before another server takes it over

## Jobs.execute

Run a function ahead of time by passing in the job document or job _id. You also have the option of providing a callback to run after the job is complete.

```javascript
Jobs.run(jobId, function (e,r) {
    if (e) {
        console.log("You're fired!")
    }
});
```

## Jobs.stop, Jobs.start

These functions allow you to start and stop the queue. Currently, they are only useful for development, because they only execute on the server that they ran on.

```javascript
Jobs.stop();
Jobs.start();
```

## Jobs.get

Get information about a pending job

```javascript
Jobs.get(jobId);
```

## Jobs.cancel

Cancel a job if it has not run yet. It will still remain in the collection for historical purposes.

```javascript
Jobs.cancel(jobId);
```

## Jobs.reschedule

Allows you to reschedule a job for a future date, as if you were creating a new job.

```javascript
Jobs.reschedule(jobId, {
	in: {
		days: 30
	}
})
```

## Jobs.clear

Clear the MongoDB collection for specific documents. 

```javascript
Jobs.clear(code, queueName)
```

The following inputs are allowed for `code`. The default is `1`.
 - `1` will remove all jobs that are "cancelled"
 - `2` will remove all jobs that are "successful" or "cancelled"
 - `3` will remove all jobs that are "successful", "cancelled" or "failed"
 - `4` will remove all jobs that are "successful", "cancelled", "failed" or "pending"

The job name can be passed as a second argument. If it is passed, the queue will only remove jobs from that queue.

## Jobs.collection

Access the Jobs collection like any MongoDB collection

```javascript
Jobs.collection.find();
Jobs.collection.find().fetch();
Jobs.collection.findOne({...});
// etc
```