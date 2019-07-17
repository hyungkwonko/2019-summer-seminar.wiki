# *Week 2: Q-learning exploit & exploration and discounted reward*

## *Exploit & Exploration:: E-greedy*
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
Most of the codes are imple

<br><br>

## *Result* 😄
![](https://github.com/hyungkwonko/2019-summer-seminar/blob/master/img/img4.png)
- Except for the first few steps, others seem to have a good result.

<br><br>

## *Reference* 📚 
[1] [Lab 4: Q-learning (table) exploit&exploration and discounted reward](https://www.youtube.com/watch?v=VYOq-He90bE&list=PLlMkM4tgfjnKsCWav-Z2F-MMFRx-2gMGG&index=7)