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

