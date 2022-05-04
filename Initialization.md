## Library Initialization Order
### This is the order in which library is initialized:

***

### 1. _QCConfig - configuration settings<br>
   -> Loading default values <br>
   -> Creating `config.json` if it doesn't exist <br>
   -> Loading values from `config.json` **only if file previously existed**
### 2. _QCLogging - program's logger<br>
   -> Creating output handlers for logger using data from `_QCConfig`
### 3. _QCBackend - backend handler<br>
   -> Loading IBM account<br>
   -> Selecting backend device
### 4. _QCBuffer - main buffer
### 5. _QCThreading - filling secondary buffer in the background<br>
   -> Start generating random numbers in the background
