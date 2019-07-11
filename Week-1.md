# [](#header-1)<span style="color:#088A08"> *Week 1-1: OpenAI GYM Games* </span>

## *Goal* 🥅
To learn how to play with OpenAI GYM games using Python.

<br><br>

## *Implementation* 💻
Most of the codes are implemented the same as the original one written by S. Kim. To point out, instead of run all at once, I modularized it and used `input()` instead of using `termios` since it is impossible to run it on Windows.

```python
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
```
- The MACRO is defined as global variables.

```python
class Lab2:
    def __init__(self, id, ep):
        cr.init(autoreset=True)
        gym.envs.registration.register(id=id, entry_point=ep, kwargs={'map_name':'4x4', 'is_slippery':False})
        self.env = gym.make(id)
        self.env.render()
```
- We can change the settings.

```python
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
- Main part of the code. I modified a little bit to run continuously even if the coder typed something else only if it is not 'q' that quits the program.

<br><br>

## *Result* 😄
It runs well on command prompt, not in IDE such as Pycharm. Especially, the color is making trouble.

### Finding the right path 
![](https://github.com/hyungkwonko/2019-summer-seminar/blob/master/img/img1.png)

<br>

### If it meets a hole
![](https://github.com/hyungkwonko/2019-summer-seminar/blob/master/img/img2.png)

<br>

### If pressed something else
![](https://github.com/hyungkwonko/2019-summer-seminar/blob/master/img/img3.png)

<br>

<br><br>

# [](#header-1)<span style="color:#088A08"> *Week 1-2: Dummy Q Learning* </span>

## *Goal* 🥅
To understand the basic concept of Dummy Q-learning by implementing elementary level Python code.

<br><br>

## *Dummy Q-learning* 📣

<br><br>

## *Implementation* 💻

<br><br>

## *Result* 😄
![](https://github.com/hyungkwonko/2019-summer-seminar/blob/master/img/img4.png)
![](https://github.com/hyungkwonko/2019-summer-seminar/blob/master/img/img5.png)


<br><br>

## *Reference* 📚 
- [Lab 2: Playing OpenAI GYM Games by Sung KIM](https://www.youtube.com/watch?v=xvDAURQVDhk&list=PLlMkM4tgfjnKsCWav-Z2F-MMFRx-2gMGG&index=3)
- [Lab 3: Dummy Q-learning (table) by Sung KIM](https://www.youtube.com/watch?v=yOBKtGU6CG0&list=PLlMkM4tgfjnKsCWav-Z2F-MMFRx-2gMGG&index=5)
