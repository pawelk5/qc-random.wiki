### The configuration file must be located in your program's running directory and be called **config.json**.
## Here's default config file:
```json
{
    "Expire": 600,
    "Log_File": "qcrandom.log",
    "Exclusions": [],

    "Buffer": {
        "Size": 100,
        "Accuracy": 64,
        "Refill": 0.5
    }
}
```

* `Expire` defines the minimum time between changing backends in seconds
* `Log_File` defines localization of log file
   * When the value is set to `stdout` the logs will be printed out to the console
* `Exclusions` is a list and defines which backends are excluded from use
   * You can check which backends are failing in log file
   * Backend names must be in quotes and separated by comma
* `Buffer` is a buffer of random numbers between 0 and 1
   * `Size` is maximum size of the buffer
   * `Accuracy` is the accuracy of generated numbers
   * `Refill` is a percentage defining when the second thread will start working represented as a number between 0 and 1
      * Default value is `0.5`, it means that the buffer will refill when its size is lower than `50%` of the original size
      * When value is set to `0.1`, it means that the buffer will refill when its size is lower than `10%` of the original size
If any setting is missing in config file, default value will be used.

## In code
Configuration file is loaded **automatically** when the library is imported. You can reload configuration file using `LoadConfig` function. For more see [Internals](https://github.com/pk8868/qc-random/wiki/Internals)