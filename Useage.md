To use this library you need to import it first

## Available functions
* GenerateRandomFraction(accuracy)
   - Generates random number between 0 and 1 (including 0 and 1)
   - `accuracy` is an int, **must be higher than 1**
* QCRandom(left, right, accuracy=16)
   - Generates random number between `left` and `right`
   - `left` is a number
   - `right` is a number, **must be higher than `left`**
   - `accuracy` is an int, set by default to 16 and **must be higher than 1**
* GetRoundFactor(accuracy)
   - returns number of decimals to round to according to accuracy



