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