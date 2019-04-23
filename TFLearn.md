
# How to install
- To install the latest stable version: 'pip install tflearn'

#Getting started
- the input layer is the observation from the environment (board state)
-  the output is the the action that the agent exerts on the environment, which will in turn return an observation.


## Don't use TensorFlow 2.0

there are missing modules and packages. 

```
pip inistall tensorflow
pip install tensorflow-1.13.1
pip uninstall tensorflow_estimator
pip install tensorflow_estimator
```