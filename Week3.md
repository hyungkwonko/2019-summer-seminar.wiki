# *Week 3: Q-learning on Nondeterministic Worlds & Q-network*

## *Q-learning on Nondeterministic Worlds*
There are two types of models we can think of.

#### Deterministic model
the output of the model is fully determined by the parameter values and the initial conditions

#### Stochastic(nondeterministic) models
Since it possesses some inherent randomness, the same set of parameter values and initial conditions will lead to an ensemble of different outputs

Most of the real-world problems are nondeterministic, and this is the reason why we have to go through it. The answer is quite simple. We can use `Q` much less than we used before but insist on our choice. This enables the model to partially learn the solving algorithm. We need to modify the Q-learning algorithm a bit with a parameter called `learning_rate`.

<br><br>

## *Q-network*

This is what `Atari` used to beat the game by the algorithm itself. It is the network learning algorithm with hidden layers. Once the parameters are tuned, it knows how to address the given problem using its trained model.

<br><br>

## *Implementation* 💻
```python
Q[state, action] = (1-lr) * Q[state, action] + lr*(reward+ gamma*np.max(Q[new_state, :]))
```
The only change is the way to update Q table as explained above.


```python
self.X = tf.placeholder(shape=[1,self.input_size], dtype=tf.float32) # input
self.W = tf.Variable(tf.random_uniform([self.input_size, self.output_size], 0, 0.01))
self.Yhat = tf.matmul(self.X, self.W) # y hat (prediction)
self.Y = tf.placeholder(shape=[1, self.output_size], dtype=tf.float32) # y
```
We use tensorflow in this example. First we make the placeholder and run the model to calculate the optimal parameters. 

```python
# one hot vectorization
def one_hot(self, x):
  return np.identity(16)[x:x + 1]

# reshape
x = np.reshape(s, [1, self.input_size])
```
We can use either one hot vectorization or reshape for the variable to fit in the model. The rest of it is pretty much the same as what we have done.

<br><br>

## *Result* 😄
![](https://github.com/hyungkwonko/2019-summer-seminar/blob/master/img/img10.png)
![](https://github.com/hyungkwonko/2019-summer-seminar/blob/master/img/img11.png)
- We can use the speed up as the message in the background of command prompt says. Will cover how to do this later on.

<br><br>

## *Reference* 📚 
[1] [Lab 5: Q-learning on Nondeterministic Worlds!](https://www.youtube.com/watch?v=VYOq-He90bE&list=PLlMkM4tgfjnKsCWav-Z2F-MMFRx-2gMGG&index=9)

[2] [Lab 6: Q-network](https://www.youtube.com/watch?v=VYOq-He90bE&list=PLlMkM4tgfjnKsCWav-Z2F-MMFRx-2gMGG&index=12)