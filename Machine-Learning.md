# WHY ML? - Gives computer ability to learn without explicit program it, Arthur Samuel (1959)
1. understand data from large dataset
2. application cant program by hand: e.g NLP, computer vision, autonomous
3. recommendation/suggestion
4. real AI/how human brain works

# E, T, P [Experience (watch/simulate what u do), Task (perform the task for an outcome), Performance (eval of outcome)]

# ML Algo
1. supervised learning
2. unsupervised learning
3. reinforcement learning
4. recommender system

# supervised learning (most common) - given a data set and already know what our correct output should look like, having the idea that there is a relationship between the input and the output.

1. fit a straight line or quadric/polynomial curve?
2. "right answers" given
3. **Regression**: predict continuous valued output - map input variables to some continuous function.
4. **Classification**: Discrete value output (0/1/...) - map input variables into discrete categories. 
5. attributes, features,...N applied in learning algorithm
6. what if INFINITE features???? Support vector machine!!

# unsupervised learning - derive structure from data where we don't necessarily know the effect of the variables.
1. data is no label, can u find the structure of the data?
2. clustering - group similar or related by different variables, such as lifespan, location, roles, and so on.
3. Non-clustering - find structure in a chaotic environment
3. shorten your program would be the outcome! IDE to implement learning algo: **Octave/Matlab**

# supervised learning - cost function, make a best straight line h0(x) which passes through these scattered data points
**1. h0(x) = 0o + 01x (hypos-thesis function)**
2. Squared error cost function, **J(0o, 01): 1/(2m) Sum of (h0(x) - y)^2,** an average difference (actually a fancier version of an average) of all the results of the hypothesis with inputs from x's and the actual output y's.
3. The mean is halved (1/2) for the convenience of the gradient descent, as the derivative term of the square function will cancel out the 1/2 term

# cost function - intuition 1 (resolve only 01, one variable)
1. goal minimize 0o, 01 in J(0o, 01)
1.1 baby step, minimize J(01)
2. setting 0o as zero, substitute 01 in h01(x) and calculate the corresponding J(01)
3. finding the lowest value of J(01) and thus 01

# cost function - intuition 2
1. goal minimize 0o, 01 in J(0o, 01)
2. 2 variables -> 3D bowl shape plot 
3. 2 variables -> yields a contour plot (ellipses/ovals), same color/contour line means they have the same value of J(0o,01) 
4. the min of J(0o, 01) is the centre of the inner most circle in contour plot

# Gradient Descent for minimizing the cost function J.
1. start with 0o, 01, common hunch: 0o=0, 01=0
2. like walking downhill, step by step
3. might end up a set of local miniums
4. iteration for j, compute with what has been provided and let variable assignments of end result as the last step

# Gradient Descent intuition 1
1. `a` is alpha, learning rate, always positive and no need to decrease over time
2. derivative term
3. go with baby step, J(01), 01 is a R number; 01 := 01 - a d/d01 J(01)
4. θ1 eventually converges to its minimum value. Repeat until convergence
5. Failure to converge or too much time to obtain the minimum value imply that our step size is wrong.

# Gradient Descent For Linear Regression
1. partial derivative term of J(0o,01)
2. recall equations from Linear Regression Model:
eq(1) - **h0(x) = 0o + 01x**
eq(2) - **J(0o, 01): 1/(2m) Sum of (h0(x) - y)^2,**
3. substitute with the eq(2) in partial derivative term of J(0o,01), then further substitute eq(2) with eq(1)
4. calculate the deriv term when (0o)j=0, (01)j=1
5. There is no local optima for J(0o, 01) in linear regression. Other than global optimum. Not guarantee to find global minimum for any function J(0o, 01)
6. without needing these multiple steps of gradient descent. That other method is called the normal equations method. But in case you've heard of that method it turns out that gradient descent will scale better to larger data sets than that normal equation method

# Linear Algebra
1. Matrix and Vector, Vector is a n x 1 matrix
2. computation efficient for having vectorisation
3. matrix matrix multiplication is key for Gradient decent algo
4. packing 1 matrix multiplication for numbers of operations
5. identity matrix, inverse, transpose. 

# Linear regression with multiple variables/features
1. features as vector
2. simple hypothesis: h0(x) = 0o + 01x
3. multiple: h0(x) = 0o + 01x1 + 02x2 + .... + 0nXn
4. -> h0(x) = 0oXo + 01x1 + 02x2 + .... + 0nXn, X0 = 1
5. -> h0(x) = 0^T X, transpose of 0

# Gradient Descent for Multiple Variable
1. J(0) = J(0o, 01, ...,0n)
2. partial derivative of J(0) for terms of 00, 01, ..., 0n aligns with previous equation

# Gradient Descent in Practice I - Feature Scaling
1. scale with large difference (skewed/skinny ellipse in contour graph) will take a long time to identify global minimum as auxiliary 
2. -1 <= Xi <= 1 range values, so that converging quicker
3. mean normalisation, except for X0 as it equals to 1
4. mean of X and range of X, i.e. max - min

# Gradient Descent in Practice II - Learning Rate
1. try alpha @ with 0.001, 0.01, 0.1, 1,.....

# Features and Polynomial Regression
1. quadratic fn, not reasonable at the far end as it drops
2. cubic fn, sounds good as far end climbs up
3. sqrt fn, flatten at the far end
4. new feature can be derive/defined by existing ones! and feature scaling is important! 

# Normal Equation intuition
1. 0 is not a real number but 1D vector, cost fn J(0o, 01,...,0n)
2. take partial derivatives = 0 for all 0x
3. trick, adding the Xo with value 1 to form a matrix
4. X is matrix of m * (n+1) and y is the m-D vector (actual value/expectation), 0 = (X^T X)^-1 X^Ty