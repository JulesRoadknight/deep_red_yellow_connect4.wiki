
https://www.tensorflow.org/install/pip

```
$ brew uninstall force python 

$ pip install virtualenv

$ sudo pip3 install -U virtualenv

$ pip install tensorflow==2.0.0-alpha0 
```

Create a virtual environment for the development. This ensures that python3 and tensorFlow are always configured in the env.

```
$ virtualenv --system-site-packages -p python3 ./venv

$ source ./venv/bin/activate
```

Now we're in the vnenv

We're using the version for beginners: ```tensorflow``` —Latest stable release for CPU-only (recommended for beginners)
```
$ pip install --upgrade tensorflow
```
To see tensore flow, type ```$ pip list```




