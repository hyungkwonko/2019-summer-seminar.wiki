# [](#header-1)<span style="color:#088A08"> *Week 1-1: OpenAI GYM Games* </span>

## *Goal 🥅*
To learn how to play with OpenAI GYM games using Python.

## *implementation 💻*
Most of the codes are implemented the same as the original one written by S. Kim. To point out, instead of run all at once, I modularized it and used `input()` instead of using `termios` since it is impossible to run it on Windows.

```python
import gym
from gym.envs.registration import register
import colorama as cr

# set MACRO as global var
LEFT = 0
DOWN = 1
RIGHT = 2
UP = 3

arrow_keys = {
    'w' : UP,
    's' : DOWN,
    'd' : RIGHT,
    'a' : LEFT
}

# setting module
class Lab2:
    def __init__(self, id, ep):
        cr.init(autoreset=True)
        gym.envs.registration.register(id=id, entry_point=ep, kwargs={'map_name':'4x4', 'is_slippery':False})
        self.env = gym.make(id)
        self.env.render()

# run program
if __name__ == "__main__":
    env = Lab2('FrozenLake-v3', 'gym.envs.toy_text:FrozenLakeEnv').env

    while True:
        # get char with input()
        key = input()
        if key not in arrow_keys.keys():
            # quit program if == 'q'
            if key == 'q':
                print("Quit program")
                break
            # continue if undefined key
            else:
                print("please check keyset")
                continue
    
        action = arrow_keys[key]
        state, reward, done, info = env.step(action)
        env.render()
        print("State: ", state, ", Action: ", action, ", Reward: ", reward, ", Info: ", info)
        # quit if done == 1
        if done:
            print("Finished with reward", reward)
            break
```
<br><br><br>

# [](#header-1)<span style="color:#088A08"> *Week 1-2: Dummy Q Learning* </span>

## *Reference* 📚 
- [Lab 2: Playing OpenAI GYM Games by Sung KIM](https://www.youtube.com/watch?v=xvDAURQVDhk&list=PLlMkM4tgfjnKsCWav-Z2F-MMFRx-2gMGG&index=3)
