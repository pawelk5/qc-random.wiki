## Available functions
* QCRandom(left, right, accuracy=16)
   - Generates random number between `left` and `right`
   - `left` is a number
   - `right` is a number, **must be higher than `left`**
   - `accuracy` is an int, set by default to 16 and **must be higher than 1**
      - accuracy defines how many possible outcomes the function can return
      - number of possible outcomes are equal to `2^accuracy`
      - return number is automatically rounded according to accuracy
* GenerateRandomFraction(accuracy)
   - Generates random number between 0 and 1 (including 0 and 1)
   - `accuracy` is an int, **must be higher than 1**
      - accuracy defines how many possible outcomes the function can return
      - number of possible outcomes are equal to `2^accuracy`
      - return number is automatically rounded according to accuracy
* GetRoundFactor(accuracy)
   - returns number of decimals to round to according to accuracy
* LoadConfig()
   - loads config file
   - it can't change log file

* GetBufferSize()
   - returns current buffer size
   - avaliable in dev branch

## Using quantum computers at IBM (IBMQ Provider)
If the account hasn't been saved on your device it will try to read the token from token.txt. If it fails the program will use local qasm simulator.

## Logs
The program automatically generates logs in file specified in config file (by default `qcrandom.log`).


