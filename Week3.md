# *Week 3: Q-learning on Nondeterministic Worlds & Q-network*

## *Q-learning on Nondeterministic Worlds*

<br><br>

## *Q-network*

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
- We can use the GPU as the message says. Will cover how to do this later on.

<br><br>

## *Reference* 📚 
[1] [Lab 5: Q-learning on Nondeterministic Worlds!](https://www.youtube.com/watch?v=VYOq-He90bE&list=PLlMkM4tgfjnKsCWav-Z2F-MMFRx-2gMGG&index=9)

[2] [Lab 6: Q-network](https://www.youtube.com/watch?v=VYOq-He90bE&list=PLlMkM4tgfjnKsCWav-Z2F-MMFRx-2gMGG&index=12)