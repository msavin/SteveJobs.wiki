For edge cases where the simple API does not cut it, Steve Jobs provides more advanced options. 

## Jobs.config

Steve Jobs comes pre-configured. However, you can tweak that configuration:

```javascript
Jobs.configure({
    autoStart: true,              
    interval: 5 * 1000,              
    startupDelay: 5 * 1000        
    maxWait: 5 * 60 * 1000, 
})
```

The values you see in the configure object are default values.

### Properties
- `autoStart` tells the queue to start automatically. 
- `interval` tells the package how often to poll the database for new jobs
- `startupDelay` tells the package how soon the package should run after the server starts up
- `maxWait` tells the package how long the queue can go inactive before another server takes it over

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

Get information about a pending job;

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
Jobs.clear(state, name)
```

The state argument allows you to specify which job states should be removed. If you leave it empty, the function will assume `success` and `cancelled`. You can specify `success`, `cancelled`, `failure`, and/oray `pending` as a string or array.

The name argument allows you to specify which queues in specific should be targeted. You can specify the name of the queues you would like to target with a string or array.

## Jobs.collection

Access the Jobs collection like any MongoDB collection

```javascript
JobsInternal.Utilities.collection
JobsInternal.Utilities.collection.find().fetch();
JobsInternal.Utilities.collection.findOne({...});
// etc
```