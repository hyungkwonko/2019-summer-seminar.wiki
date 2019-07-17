# *Week 2: Q-learning exploit & exploration and discounted reward*

## *Exploit & Exploration: E-greedy*
`Exploit` means to go with the previous solution we found already. On the other hand, `Exploration` means - like its original meaning - finding a new path with a random number `e`, which may differ from the previous one. This technique can be used to achieve the best solution for the given problem since it's easy to end up with one of the local optima. As the ratio of `Exploit` to `Exploration` depends a lot on the e-value, it is important to find the best one. For example, we can set e = 0.1. Then whether to exploit or explore is determined by the relationship between 0.1(`e`) and the random number. There exist many modified forms. Some of the examples are listed below. 

#### Decaying E-greedy
This is to make the `e` value conservative(small) as the training time goes on.

#### Adding random noise
This is to add a random noise for each element in the list.

<br><br>

## *Discounted Reward*
During the training, `Gamma` - a number between 0 and 1 - is multiplied to future rewards where the number of multiplication is proportion to the distance from the current step. This makes the detour not to be chosen as taking it has a smaller reward.


<br><br>

## *Implementation* 💻
```python
            # The Q-Table learning algorithm
            while not done:
                if(noise):
                    # Add noise - Choose an action by greedily (with noise) picking from Q table
                    action = np.argmax(Q[state, :] + np.random.randn(1, self.env.action_space.n) / (i+1))
                else:
                    # Choose an action by e value
                    if(np.random.rand(1) < e):
                        action = self.env.action_space.sample()
                    else:
                        action = np.argmax(Q[state, :])
```
I've put two algorithms into if conditional statement, so we can choose and use one of them.

```python
# run program
if __name__ == "__main__":
    # Set env
    l4 = Lab4('FrozenLake-v3', 'gym.envs.toy_text:FrozenLakeEnv')
    
    # User choose
    noise = input("E/E(0) or Noise(1)? ")
    
    # Run algorithm
    Q, rList = l4.algorithm(iter = num_episodes, noise = int(noise), gamma = gamma)
```
The user can type in 0(E/E) or 1(Noise).

<br><br>

## *Result* 😄
![](https://github.com/hyungkwonko/2019-summer-seminar/blob/master/img/img6.png)
![](https://github.com/hyungkwonko/2019-summer-seminar/blob/master/img/img7.png)
- Success rate changed from run to run but the average was between 0.8 ~ 0.9. 

![](https://github.com/hyungkwonko/2019-summer-seminar/blob/master/img/img8.png)
![](https://github.com/hyungkwonko/2019-summer-seminar/blob/master/img/img9.png)
- When running with the Noise, the accuracy was higher than the previous method. 


<br><br>

## *Reference* 📚 
[1] [Lab 4: Q-learning (table) exploit&exploration and discounted reward](https://www.youtube.com/watch?v=VYOq-He90bE&list=PLlMkM4tgfjnKsCWav-Z2F-MMFRx-2gMGG&index=7)