### Internal structure
## Classes
* _QCLogging - built-in logger initialized when the library is imported
   - logger - Logger object from logging library
   - _QCLogging object is automatically created as _qclogger
* _QCBackend - built-in backend handler
   - Updates backend automatically
   - _QCBackend object is automatically created as _qcbackend

## Private functions
* ConfigCheck()
   - Loads IBMQ profile, if it fails, it will try to load token from token.txt
   - Profile is automatically loaded when qcpython is imported
* ChooseBackend()
   - Chooses least busy backend, if not found, returns local qasm simulator