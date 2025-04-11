```python
import qcrandom

print(qcrandom.QCRandom(0, 10, 16))
print(qcrandom.QCRandom(0, 10, 64))
```
The program will generate two random number between 0 and 10, one with accuracy equal 16 and one with accuracy equal 64.<br>
Depending on the length of the queue on a quantum device, this script can take anywhere from 1 to 2 minutes to run.

## Example output
```
5.4435
6.226570562074873
```