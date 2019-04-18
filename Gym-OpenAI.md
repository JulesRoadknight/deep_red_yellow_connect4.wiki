## Install
Install this in the venv, which is where Python3 and pip3 are located as these versions are required for Gym's OpenAI

http://gym.openai.com/docs/

```
pip install gym
```

## Dumb cartpole

Create a cartpole.py file. This is an example of the cartpole not having been trained. Paste this code into it:

```
import gym
env = gym.make('CartPole-v0')
env.reset()
for _ in range(1000):
    env.render()
    env.step(env.action_space.sample()) # take a random action
env.close()
```
Run the file with python ```cartpole.py```

To run MsPacman-v0, you need to install Atari, thus:
```
pip install 'gym[atari]'
```
## Trained cartpole

To see the cartpole learning, replace the code in the file with this:
```
import gym
env = gym.make('CartPole-v0')
for i_episode in range(20):
    observation = env.reset()
    for t in range(100):
        env.render()
        print(observation)
        action = env.action_space.sample()
        observation, reward, done, info = env.step(action)
        if done:
            print("Episode finished after {} timesteps".format(t+1))
            break
env.close()
```
The numbers being printed out are the ```observation```. They are: position of the pole, position of the cart and some other data. 

## Example
https://www.youtube.com/watch?v=3zeg7H6cAJw
Tutorial notes on this are found here: https://pythonprogramming.net/openai-cartpole-neural-network-example-machine-learning-tutorial/

1. Create the environment and define the learning parameters
2. Create the training data
3. Train the model based

## Create the environment

```
pip install tensorflow (or tensorflow-gpu, but that needs dependencies)
pip install tflearn
import gym, random, numpy as np, tflearn 

LR = 1e^-3 << [ie 0.001] this is the learning rate
env = gym.make('<environment name>')
env.reset << gets the env started
goal_steps = 500 ``` << every frame where we balance the pole, we get a score for every frame where the pole is still balanced 
score_requirement << we're learning from random moves, so for every frame that has a score 50
initial_games = 10000
```
When choosing an algorithm:
- lower number of episodes >> better algorithm

## Create the training data

## Train the neural network
Use tensorflow


## Creating a New Environment

### openai docs
https://github.com/openai/gym/blob/master/docs/creating-environments.md


### Other help
https://stackoverflow.com/questions/45068568/how-to-create-a-new-gym-environment-in-openai

## Research on Reinforcement Learning

https://www.youtube.com/watch?v=3zeg7H6cAJw


 