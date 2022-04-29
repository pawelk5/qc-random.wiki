## Setting log file
You can define log file in `config.json` under `"Log_File": `. By default this is set to `qcrandom.log`. You can change it to any valid filepath. When the value is equal to `stdout` the logs will be printed out to console.

Since (0.3-1 [IN DEV]) you can specify multiple outputs like this:
```json
"Log_File": ["qcrandom.log", "stdout"]
```
The logs will be simultaneously saved to the file and to the console. There is also an option to use stderr stream by setting one of the log files to `stderr`. Leaving an empty list in this setting means logs won't be avaliable anywhere.

## Logs
After importing this library you may see something like this in your log file:
```
2022-04-28 15:42:49,825: INFO> Loading account...
2022-04-28 15:42:55,104: INFO> Account loaded succesfully!
2022-04-28 15:42:55,105: INFO> Selecting backend...
2022-04-28 15:43:06,642: INFO> Selected ibmq_belem!
2022-04-28 15:43:06,642: INFO> Second thread started working, main buffer size 0
2022-04-28 15:47:26,056: INFO> 
Job Status: job is being validated
Job Status: job is queued (7)     
Job Status: job is queued (6)     
Job Status: job is queued (5)     
Job Status: job is queued (4)     
Job Status: job is queued (3)     
Job Status: job is queued (1)     
Job Status: job is actively running
Job Status: job has successfully run

2022-04-28 15:47:26,903: INFO> Second thread finished working, main buffer size 0, secondary buffer size 100
```

The first 4 lines show loading your ibmq account and selecting a quantum device at IBM.
The rest of the file shows the results of the second thread's work. `Job status` logs are logged after the job has completed on a quantum device. You can also inspect when the second thread stopped working and how many numbers were left in the main buffer. You can use these values to adjust your buffer size and refill threshold settings in the configuration file.
