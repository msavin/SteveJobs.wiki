# Jobs.config

Steve Jobs comes pre-configured. However, you can tweak that configuration:

```javascript
Jobs.configure({
    autoStart: true,                // default is true
    timer: 5 * 1000,                // how often to check for new jobs
    startupDelay: 5 * 1000          // how soon to run after the server has started
    activityDelay: 5 * 60 * 1000,   // how long a server can slack off for before another server takes over
})
```