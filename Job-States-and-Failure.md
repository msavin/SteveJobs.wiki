## Job States 

Jobs can have four different states:
 - `pending`
 - `failed`
 - `succeeded`
 - `canceled`

Jobs that have failed will be re-tried whenever the a server becomes active (never give up!). It will attempt to run them one at a time until it goes through all of them. That way, if you deploy a fix it will be tried automatically.

After it goes through the failed entries, it will go through the pending jobs. After that, it will poll the database every 5 seconds to see if there is anything new. Jobs that are Pending and/or Failed can be canceled with `Jobs.cancel(jobId)`. 