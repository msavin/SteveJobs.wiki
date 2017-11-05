For edge cases where the simple API does not cut it, Steve Jobs provides more advanced options. 

# Jobs.config()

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

## Jobs.clear

Jobs that have succeeded or are canceled can be cleared with `Jobs.clear`. The function will automatically clear dormant documents, which are those which have succeeded or have been canceled. However, the function also accepts two arguments. If you can pass in one `true` argument, it will remove failed jobs, and if you pass in `true, true`, it will remove all the jobs.

```javascript
Jobs.clear()
```

## Jobs.collection

Access the Jobs collection like any MongoDB collection

```javascript
Jobs.collection.find();
Jobs.collection.find().fetch();
Jobs.collection.findOne({...});
// etc
```