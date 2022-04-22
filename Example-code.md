```python
import qcrandom

print(qcrandom.QCRandom(0, 10, 16))
print(qcrandom.QCRandom(0, 10, 64))

print(qcrandom.GenerateRandomFraction(16))
print(qcrandom.GenerateRandomFraction(4))
```
The program will generate two random number between 0 and 10, one with accuracy equal 16 and one with accuracy equal 64 and two random numbers between 0 and 1 with accuracies 16 and 4.<br>
Depending on the queues on quantum devices, this program can take anywhere from 1 to 2 minutes.

## Example output
```
5.4435
6.226570562074873
0.9778
0.25
```

## Logs
This program automatically generates logs in file specified in config file. After running this program you may see something like this:
```
2022-04-22 09:20:46,853: INFO> Loading account...
2022-04-22 09:20:52,513: INFO> Account loaded succesfully!
2022-04-22 09:20:52,513: INFO> Selecting backend...
2022-04-22 09:21:02,548: INFO> Selected ibmq_quito!
Fri Apr 22 09:21:09 2022
Job Status: job is being validated
Job Status: job is queued (3)     
Job Status: job is queued (2)     
Job Status: job is queued (1)     
Job Status: job is actively running
Job Status: job has successfully run
```