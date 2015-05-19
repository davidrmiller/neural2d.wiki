Here are the transfer functions that are available for use in neural2d. If not specified, all
neurons will use tanh. The transfer function can be specified per-layer with the tf parameter in the
topology config file (see the 
[README.md](https://raw.githubusercontent.com/davidrmiller/neural2d/master/README.md) and [[ParameterList]]
for more information).

tanh
----

![](https://raw.github.com/davidrmiller/neural2d/master/images/tf-tanh.png)  
![](https://raw.github.com/davidrmiller/neural2d/master/images/tf-tanh-derivative.png)

logistic
--------

![](https://raw.github.com/davidrmiller/neural2d/master/images/tf-logistic.png)  
![](https://raw.github.com/davidrmiller/neural2d/master/images/tf-logistic-derivative.png)

linear
------

![](https://raw.github.com/davidrmiller/neural2d/master/images/tf-linear.png)  
![](https://raw.github.com/davidrmiller/neural2d/master/images/tf-linear-derivative.png)


ramp
----

![](https://raw.github.com/davidrmiller/neural2d/master/images/tf-ramp.png)  
![](https://raw.github.com/davidrmiller/neural2d/master/images/tf-ramp-derivative.png)

gaussian
--------

![](https://raw.github.com/davidrmiller/neural2d/master/images/tf-gaussian.png)  
![](https://raw.github.com/davidrmiller/neural2d/master/images/tf-gaussian-derivative.png)

ReLU
--------

This is a softplus approximation of a ReLU.

![](https://raw.github.com/davidrmiller/neural2d/master/images/tf-ReLU.png)  
![](https://raw.github.com/davidrmiller/neural2d/master/images/tf-ReLU-derivative.png)

