Welcome to the ml-2021 wiki!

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
1. h0(x) = 0o + 01x (hypos-thesis function)
2. Squared error cost function, J(0o, 01): 1/(2m) Sum of (h(x) - y)^2, an average difference (actually a fancier version of an average) of all the results of the hypothesis with inputs from x's and the actual output y's.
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
5.

