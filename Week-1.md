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
To understand the basic concept of Q-learning by implementing elementary level Python code.

<br><br>

## *Q-learning in Frozen Lake* 📣
Unlike us, the agent can only check the current state, thereby reaching out to the goal is not easy for it. To solve this problem, we need to have a rule, so-called policy, to follow. It is natural that the right policy will take the agent to the right goal. When setting it, we use `Q` that is like a hint from the past experience to ask whether the next step is safe or not. Depending on the action of an agent, it will get the immediate reward that is accumulated on the `Q` as time on. More firm meaning of Q-learning is well written in the original paper [3], so I've copied it below for reference.
> Q learning (Watkins, 1989) is a simple way for agents to learn how to act optimally in controlled Markovian
domains. It amounts to an incremental method for dynamic programming which imposes limited computational
demands. It works by successively improving its evaluations of the quality of particular actions at particular states.
This paper presents and proves in detail a convergence theorem for Q learning based on that outlined in Watkins
(1989). We show that 0~-learning converges to the optimum action-values with probability 1 so long as all actions
are repeatedly sampled in all states and the action-values are represented discretely. We also sketch extensions
to the cases of non-discounted, but absorbing, Markov environments, and where many O~ values can be changed
each iteration, rather than just one (Watkins et al., 1992).

<br><br>

## *Implementation* 💻
The code is almost the same as what is given at the video, except for the modularization. 
```python
class Lab3:
    def __init__(self, id, ep):
        gym.envs.registration.register(id=id, entry_point=ep, kwargs={'map_name':'4x4', 'is_slippery':False})
        self.env = gym.make(id)
        self.env.render()
```
- The class `Lab3` is like `Lab2` in the previous code, but color code is removed.

```python
# source: https://gist.github.com/stober/1943451
def rargmax(vector):
    # Argmax that chooses randomly among eligible maximum idices.
    m = np.amax(vector)
    indices = np.nonzero(vector == m)[0]
    return pr.choice(indices)
```
- This part is to get access of random direction to the next move.

<br><br>

## *Result* 😄
![](https://github.com/hyungkwonko/2019-summer-seminar/blob/master/img/img4.png)
- Except for the first few steps, others seem to have a good result.

![](https://github.com/hyungkwonko/2019-summer-seminar/blob/master/img/img5.png)
- When running on Windows command prompt, it worked well.

<br><br>

## *Reference* 📚 
[1] [Lab 2: Playing OpenAI GYM Games by Sung KIM](https://www.youtube.com/watch?v=xvDAURQVDhk&list=PLlMkM4tgfjnKsCWav-Z2F-MMFRx-2gMGG&index=3)

[2] [Lab 3: Dummy Q-learning (table) by Sung KIM](https://www.youtube.com/watch?v=yOBKtGU6CG0&list=PLlMkM4tgfjnKsCWav-Z2F-MMFRx-2gMGG&index=5)

[3] [Watkins, C. J. C. H., and Dayan, P. (1992). Q-learning. Machine Learning, 8, 279-292.](https://link.springer.com/content/pdf/10.1007/BF00992698.pdf)