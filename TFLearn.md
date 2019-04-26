
# How to install
- To install the latest stable version: ```pip install tflearn```

## Getting started
- the input layer is the observation from the environment (board state)
-  the output is the the action that the agent exerts on the environment, which will in turn return an observation.


## Don't use TensorFlow 2.0

There are missing modules and packages. 
So I reverted back to the previous version - TensorFlow 1.13.1 and then uninstalled and re-installed ```tensorflow_estimator```

```
pip uninstall tensorflow
pip install tensorflow==1.13.1
pip uninstall tensorflow_estimator
pip install tensorflow_estimator
```