```python
import qcrandom

print(qcrandom.QCRandom(1,100,64))
print(qcrandom.QCRandom(-10,10))
print(qcrandom.GenerateRandomFraction(8))
```
The program will generate random number between 1 and 100 with accuracy equal to 64, a number between -10 and 10 with default accuracy and random fraction with accuracy of 8.<br>
Depending on the queues on quantum devices, this program can take anywhere from 1 to 2 minutes.

## Example output
```
4.134190725738884
-4.7256
0.929
```

## Logs
This program automatically generates logs in file specified in config file. After running this program you may see something like this:
```
2022-04-15 10:17:53,011: INFO> Loading account...
2022-04-15 10:17:58,418: INFO> Account loaded succesfully!
2022-04-15 10:17:58,418: INFO> Selecting backend...
2022-04-15 10:18:08,942: INFO> Selected ibmq_lima!
Fri Apr 15 10:18:15 2022
Job Status: job is being validated
Job Status: job is queued (1)     
Job Status: job is actively running
Job Status: job has successfully run
Fri Apr 15 10:18:40 2022
Job Status: job is being validated
Job Status: job is actively running
Job Status: job has successfully run
Fri Apr 15 10:18:55 2022
Job Status: job is being validated
Job Status: job is actively running
Job Status: job has successfully run
```