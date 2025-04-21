### The configuration file must be located in your program's running directory and be called **config.json**.
## Here's default config file:
```json
{
    "LogFiles": ["qcrandom.log"],
    "BackendExpireTime": 600,
    "BackendExclusions": [],

    "BufferSize": 100,
    "BufferAccuracy": 64,
    "BufferRefill": 0.5
}
```
* `LogFiles` defines logging outputs
   * When the value is set to `stdout` the logs will be printed out to the console. If it's set to `stderr` the logs will be printed out to the `stderr` stream
   * You can specify multiple logging outputs
   * Logging outputs must be in quotes and separated by comma
   * You can insert empty list here, then logs won't be emitted anywhere
   * You can learn more about logging system [here](https://github.com/pawelk5/qc-random/wiki/Logging-system)
* `BackendExpireTime` defines the minimum time between changing backends in seconds
   * Changing backends (quantum computers) is time-expensive, so it is recommended to leave this value between 5 and 10 minutes
* `BackendExclusions` is a list and defines which backends are excluded from use
   * You can check which backends are failing in log file
   * Backend names must be in quotes and separated by comma
* `BufferSize` is maximum size of the buffer
   * This value also applies to secondary buffers size
* `BufferAccuracy` is the accuracy of generated numbers
   * It is recommended to set this value at around 32 to 64
* `BufferRefill` is a percentage defining when the second thread will start working represented as a number between 0 and 1
   * Default value is `0.5`, it means that the buffer will refill when its size is lower than `50%` of the original size
   * When value is set to `0.1`, it means that the buffer will refill when its size is lower than `10%` of the original size
If any setting is missing in config file, default value will be used.

## In code
Configuration file is loaded **automatically** when the library is imported. You can reload configuration file using `LoadConfig` function. For more see [Internals](https://github.com/pawelk5/qc-random/wiki/Internals)