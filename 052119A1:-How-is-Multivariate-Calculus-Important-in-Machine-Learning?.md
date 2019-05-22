##### ***Multivariate Calculus?***
- ***"Multivariate"*** implies multiple variables. So it is a field of calculus which involves multiple variables
- For example, the functions z=f(x,y), where x, y are input variables.

***So we can easily see the similarity, most of the Machine Learning algorithms are trained on multiple features (variables), therefore understanding how the multivariate calculus works is crucial for all of us.***

***Properties in Multivariate Calculus***
- for two functions y=f(x), and x=g(z), see the dependence? We can rewrite them in composite form:
                
      y=f(g(z))
- and the derivative of y with respect to z is

      dy/dz = (dy/dx)*(dx/dz)
- similarly if y=f(m,n), m=g(z), n=k(z), then we have

      y=f(g(z), k(z)) and the derivative of y w.r.t z is
      
      dy/dz = (dy/dm)*(dm/dz) + (dy/dn)*(dn/dz)

***So far the derivatives we see are called TOTAL DERIVATIVE, this is a term opposite to what we are gonna introduce next, the partial derivatives, which we use to observe the rate of change of output variable with respect to a single one of all input variables.***
- Consider function z=f(x,y)=x^2+y
- then the partial derivatives are,

      dz/dx = 2x + 0
     
      dz/dy = 0 + 1, combine these two we have the multivariate derivative,

      Af(x,y) = [dz/dx, dz/dy] = [2x,1]

***How is Multivariate Calculus Used in Machine Learning?***
- It is shown in some main areas, as below:
- In a SUPPORT VECTOR ALGORITHM, it can be used to find the max margin.
- In EM algorithm, it is used to find maxima;
- The optimization problem;
- In gradient descend, it is used to find the local and global maxima.

Let's assume we are attempting to forecast a variable dependent on multiple variables. E.g., we want to predict monthly rainfall which is dependent on temperature, wind speed and so on. Then we can decide to use the linear regression algorithm.

Linear algorithm with multiple variables is known as multiple linear regression.

The purpose os the linear regression is to fit the actual values as closely as possible. We quantify the difference between the predicted and actual values by using a loss (or cost) function. This loss function could be based on the ***mean squared error(MSE)*** or ***root mean squared error*** algorithms.

Then we are going to repeat the exercise until the loss function converges and we reach the minimum value. When an algorithms meets its target, it known as converging. **This is achieved by using the gradient descend algorithm which internally depends on the techniques of multivariate partial calculus.**

***Learn More About MSE***
- It is the mean of the residuals (error) squared.
- Residual is the difference of fitted values y-hat and actual values y. Some residuals would be positive and some would be negative, so we square them and sum up. This is known as sum of squared residuals: SSR
- We can calculate the mean of y from the points of y. And calculate the difference between value of best fit line and mean of Y. Square the differences and then sum the values. This final value is known as sum of squared deviations of y from its mean: ESS (Explained Sum of Square)

***Root Mean Squared Error***
1. Calculate the difference between the prediction and actual observation.
2. Square the difference
3. Sum the squared difference
4. Divide the sum of squared differences by total number of observations.
5. Calculate the square root of it.

Remember the aim of the algorithms is to compute the difference between actual and predicted values. The closer the fit, the lower the value of the cost function and better trained the algorithm is.

Every time we run the regression algorithm, we change the values of the inputs, and compute the outputs and calculate the cost function. But we do not know how to change.

***Understanding Gradient Descent***
- The Gradient Descent relies heavily on multivariate calculus to find the minimum points.
- The algorithm "GD" is used to find the minima and/or maxima of a function. The function could be the cost of a machine learning algorithm.

Here we use a term called "the learning rate", denoted as *alpha*. Gradient descend finds the rate of change of the variables and adjusts to move towards the minimum point. The minimum point in this case is the values of the input variables which will give us the minimum value for the cost function.
- If there are two more variables involved then you will need to compute partial derivatives with respect to both of the variables individually.
- The minimum point is when the derivative is 0.
- To find gradient descend for multiple variables, we will have to treat each variables separately by making all of the other variables constant and then find the partial derivative of the function.