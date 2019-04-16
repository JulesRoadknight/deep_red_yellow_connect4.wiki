## Install TensorFlow
https://www.tensorflow.org/install/pip

Check you have the following versions:
```
python3 --version
pip3 --version
virtualenv --version

```
If not, run the following commands to install/update everything: 

```
$ brew uninstall force python 

$ sudo pip install virtualenv

$ sudo pip3 install -U virtualenv

$ sudo pip install tensorflow==2.0.0-alpha0 
```

Create a virtual environment for the development. This ensures that python3 and tensorFlow are configured and always running in the env.

```
$ virtualenv --system-site-packages -p python3 ./venv

$ source ./venv/bin/activate
```

Now we're in the vnenv.

We're using the version for beginners: ```tensorflow``` —Latest stable release for CPU-only (recommended for beginners)
```
$ pip install --upgrade tensorflow
```
To see tensor flow, type ```$ pip list```

Now in the virtual environment we're running python3.


## Hello World in python

https://www.sohamkamani.com/blog/2018/01/07/tensorflow-introduction/
```
import tensorflow as tf

a = tf.placeholder(tf.float32) .   << placeholders require values to be passed in the sess.run()
b = tf.placeholder(tf.float32)

c = a + b

sess = tf.Session()
print(sess.run(c, {a: 1, b:5})) .  << 1 and 5 are tensors, the pipeline is the flow. Tensors can be matrices, vectors...
```
matmul: matrix multiplication






