# Secondary Features

For edge cases where the simple API does not cut it, Steve Jobs provides more advanced options. 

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

Clear completed and/or canceled jobs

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