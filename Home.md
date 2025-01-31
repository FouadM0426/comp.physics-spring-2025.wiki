Lab 1.
# Goals
The goal of this lab was to help improve and understand the following concepts. Functions,lists,conditionals, markdowns, loops and Plotting, these concepts are the foundations to help build upon further code that will be used in the future.
#overview
Conditional statements are used to helps with items that would be repetitive by hand, or to create a variable that will continue to add onto itself
examples 
```python
# Use a while loop to print out the even numbers from 0-10 (inclusive)
i = 0
while i in range(0,11,2):
  print(i)
  i +=2

totalsum = 0
while totalsum in range(0,100,3):
  print(totalsum)
  totalsum += number


# Test whether or not 18/2 is the same as 36/4
x=18/2
y=36/4
if x==y:
  print("they are equal")
else:
  print("man im slow at this")
```
#plotting on python, along with creating functions
Creating functions and plotting functions the importance of these functions it allows us to allow variables to continuously change without having to reset or hard code the variables back into the code.This also allows graphs to be created for any set variable we set, allowing us to change the domain and range of the graph and the sizing allowing many customizations.
```python
# Your code here
import matplotlib.pylab as plt
import numpy as np

theta= np.linspace(0,2*math.pi,100)

plt.figure()

plt.subplot(3,1,1)
plt.plot(theta, np.sin(theta),"bo", markersize= 4, alpha= .5)
plt.subplot(3,1,2)
plt.plot(theta, np.cos(theta), "k*");
plt.subplot(3,1,3)
plt.plot(theta, np.cos(theta), "k*");
plt.plot(theta,np.sin(theta), "bo")
![download](https://github.com/user-attachments/assets/5dcb649f-634d-4f2b-93e3-0a71b5ae4d78)
```


 