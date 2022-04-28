## Setting log file
You can define log file in `config.json` under `"Log_File": `. By default this is set to `qcrandom.log`. You can change it to any valid filepath. When the value is equal to `stdout` the logs will be printed out to console.

Since (0.2-5 [IN DEV]) you can specify multiple outputs like this:
```json
"Log_File": ["qcrandom.log", "stdout"]
```
The logs will be simultaneously saved to the file and to the console. There is also an option to use stderr stream by setting one of the log files to `stderr`.

## Logs