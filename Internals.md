# Internal structure
## Classes
* _QCConfig - built-in representation of config file
   - LoadConfig() - loads config from config.json
   - _QCConfig object is automatically created as _qcconfig
   - ### ONLY IN DEV BRANCH
* _QCLogging - built-in logger initialized when the library is imported
   - logger - Logger object from python logging library
   - _QCLogging object is automatically created as _qclogger
* _QCBackend - built-in backend handler
   - Updates backend automatically
   - _QCBackend object is automatically created as _qcbackend

## Variables
* `_qcbuffer` - buffer holding numbers between 0 and 1
   - ### Avaliable only in dev branch
## Private functions
* ConfigCheck()
   - Loads IBMQ profile, if it fails, it will try to load token from token.txt
   - Profile is automatically loaded when qcpython is imported
* ChooseBackend(NotASimulator=False)
   - Chooses least busy backend, if not found, returns local qasm simulator
      - If NotASimulator is equal to True then if no quantum device is avaliable it will return a string containing an error message otherwise it will return local qasm simulator
* GenerateBuffer(accuracy, buffersize)
   - Fills `_qcbuffer` with numbers between 0 and 1 with specified accuracy
   - `accuracy` means the same and has the same requirements like in GenerateRandomFraction and QCRandom functions
   - `buffersize` specifies number of numbers that are created
   - ### Avaliable only in dev branch
* CheckBufferState()
   - If buffer is empty it will call GenerateBuffer with parameters specified in config file