## Install and playing around
Install this in the venv, which is where Python3 and pip3 are located as these versions are required for Gym's OpenAI

http://gym.openai.com/docs/

```
pip install gym
```

Create a cartpole.py file 
Paste this code into it:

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

