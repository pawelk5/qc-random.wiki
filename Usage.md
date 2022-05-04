## Available functions
* QCRandom(left, right, accuracy=16)
   - Generates random number between `left` and `right`
   - `left` is a number
   - `right` is a number, **must be higher than `left`**
   - `accuracy` is an int, set by default to 16 and **must be higher than 1**
      - accuracy defines how many possible outcomes the function can return
      - number of possible outcomes are equal to `2^accuracy`
      - return number is automatically rounded according to accuracy
   - If there are no avaliable numbers it will wait untill refilling ends
      - You can check if there are any numbers avaliable using `GetNumberCount()` function
* GetRoundFactor(accuracy)
   - returns number of decimals to round to according to accuracy
* LoadConfig()
   - loads setting from the config file
* GetNumberCount()
   - returns number of avaliable numbers (main and secondary buffer sizes combined)

## Using quantum computers at IBM (IBMQ Provider)
If the account hasn't been saved on your device it will try to read the token from token.txt. If it fails the program will use local qasm simulator.

## Logs
The program automatically generates logs in file specified in config file (by default `qcrandom.log`). You can learn more about them on [Logging system](https://github.com/pk8868/qc-random/wiki/Logging-system) page.


