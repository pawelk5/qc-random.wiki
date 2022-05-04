# Internal structure
## Classes
* _QCConfig - built-in representation of config file
   - LoadConfig() - loads config from config.json
   - _QCConfig object is automatically created as _qcconfig
* _QCLogging - built-in logger initialized when the library is imported
   - logger - Logger object from python logging library
   - _QCLogging object is automatically created as _qclogger
* _QCBackend - built-in backend handler
   - Updates backend automatically
   - _QCBackend object is automatically created as _qcbackend
* _QCThreading - built-in multithreading handler
   - Contains second buffer (which gets copied when main buffer is empty)
   - Contains Thread object, which handles generating numbers in the background
## Variables
* `_qcbuffer` - buffer holding numbers between 0 and 1
## Private functions
* ConfigCheck()
   - Loads IBMQ profile, if it fails, it will try to load token from token.txt
   - Profile is automatically loaded when qcpython is imported
* ChooseBackend(NotASimulator=False)
   - Chooses least busy backend, if not found, returns local qasm simulator
      - If NotASimulator is equal to True then if no quantum device is avaliable it will return a string containing an error message otherwise it will return local qasm simulator
* GenerateBuffer(accuracy, buffersize)
   - Fills `_qcbuffer` with numbers between 0 and 1 with specified accuracy
   - `accuracy` means the same and has the same requirements like in QCRandom functions
   - `buffersize` specifies number of numbers that are created
* CheckBufferState()
   - If buffer is empty it will call GenerateBuffer with parameters specified in config file
* _QCGenerateBuffer()
   - Wrapper around GenerateBuffer, passing accuracy and buffersize from config file
   - Used by _QCThreading class to do multithreading easier
* GetMainBufferSize()
   - Returns main buffer size
* CalculateFraction(strValue, accuracy)
   - Calculates number between 0 and 1 based on binary numbers returned from qiskit job
* GetNumber()
   - Returns first number from buffer and removes it off the list
* GetRefillThreshold()
   - Returns main buffer size threshold, below which refilling will start in the background