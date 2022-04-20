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

## Private functions
* ConfigCheck()
   - Loads IBMQ profile, if it fails, it will try to load token from token.txt
   - Profile is automatically loaded when qcpython is imported
* ChooseBackend(NotASimulator=False)
   - Chooses least busy backend, if not found, returns local qasm simulator
      - If NotASimulator is equal to True then if no quantum device is avaliable it will return a string containing an error message otherwise it will return local qasm simulator