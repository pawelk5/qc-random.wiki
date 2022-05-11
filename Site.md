## There is a website located in the `site` catalog.
### Site
This site uses qcrandom to generate random numbers. It provides simple interface to interact with the library.

### Setup
It requires flask and qcrandom installed on your machine.

You can install flask through pip using command:
```
pip install flask
```

Then you can run it using:
```
python viev.py
```
Or build a docker image using docker's build command.

You also need to include `token.txt` with your IBM Quantum token if you want to use quantum devices.
