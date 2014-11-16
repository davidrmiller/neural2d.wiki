A common hello-world test of a neural net is to train it to perform the
exclusive-OR function. Here is a description of how to do that with
neural2d.

The XOR function has two inputs and one output, all binary. Here
is the truth table for XOR:

     F F => F  
     F T => T  
     T T => T  
     T F => F

First, we'll define the topology config file for a two-input,
one-output net with one hidden layer of four neurons. We'll name
this file topology-xor.txt:

     input size 2
     layer1 size 4 from input
     output size 1 from layer1

Next, we'll make an input training data config file, consisting of
one training sample for each possible input pattern. We'll use the
syntax that specifies the literal input values. We'll name this file
inputData-xor.txt. We'll use the values -1 and 1 to represent false
and true:

     { -1 -1 } -1
     { -1  1 }  1
     {  1 -1 }  1
     {  1  1 } -1

Next, we'll launch the neural2d program, specifying the toplogy and 
input data config files, and the file in which we want to save the 
trained weights::

     ./neural2d topology-xor.txt inputData-xor.txt weights.txt 

In just a few seconds, the net will announce that it has solved the
problem. The weights file will be written. You have a trained net.
The final screen will look something like this:

![xor solved](https://raw.github.com/davidrmiller/neural2d/master/images/xor-console-done.png)
