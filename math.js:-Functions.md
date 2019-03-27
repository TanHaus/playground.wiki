# Introduction

Functions are grouped according to their similar purposes. Each function is a property member of a JavaScript object, whose name suggests a feature set of that object.

For example, the object `Solver` contains all functions to solve mathematical equations implemented implemented by me. There is a function called `cubicEqn` which returns the solution set of a cubic equation, specified by the coefficients passed as arguments to the function. To call this fucntion:
```javascript
math.Solver.cubicEqn(1,5,4,3);
// It will return an Array [ -4.220692819987324 ]
``` 

# Random

This object contains all the functions that help to generate random values. All functions are based on the result returned by `Math.random()`. which does not produce cryptographically secure random numbers. These functions are meant to set up random initial conditions for my web apps.

__integer(min,max,signed=false)__:
- Return a random integer ranging from `min` to `max` inclusive. Each integer within the range has equal probability of being selected.

- `signed` parameter determines whether the function should return negative number as well.
    - If `true`: there is a 50% probability that the return value will have negative sign. However, this only happens when the `min` value is non-negative. Otherwise, the `signed` value is ignored.
    - If `false` (default): the return value is returned as normal.

__pickFromArray(members)__:
Return a random number from the array `member` with equal probability of being chosen for each array member.

__normal(mean=0,sd=1)__:
Return a random sample from a normal distribution, using the Box-Muller transform. The mean and standard deviation of the normal distribution are specified by the arguments passed to the function.

# Calculus
__diff(func,x,dx,n)__:

__pdiff(func)__:

__integrate(func,x1,x2,dx)__:

# Optimization
__minima(func,x0=0,dfunc,accuracy=1e-15,step=0.01)__:

__maxima(func,x0=0,dfunc,accuracy=1e-15,step=0.01)__:

# Matrix
__multiply(matrix1,matrix2)__:

__add(matrix1,matrix2)__:

__scale(matrix,scalar)__:

__extract(matrix,x0,y0,x1,y1)__:

__clone(matrix)__:

__rowOperations.swap(matrix,row1,row2)__:

__rowOperations.scale(matrix,row,scalar)__:

__rowOperations.addRow(matrix,source,operand,scalar=1)__:

__echelonForm(matrix)__:

__reducedEchelonForm(matrix)__:

# Vector
__dot(vec1,vec2)__:

__cross(vec1,vec2)__:

__magnitude(vec)__:

__add(vec1,vec2)__:

__scale(vec,scalar)__:

# Solver
__simultaneousEqn(matrix)__:

__findRootEqn(func,x0=0,dfunc,accuracy=1e-15)__:

__quadraticEqn(a,b,c,complex=false)__:

__cubicEqn(a,b,c,d,complex=false)__:

# Graph
__drawAxis(xRange,yRange,canvas)__:

__plotFn(Fn,xRange,yRange,step,canvas,color='blue')__:

__plot(xSeq,ySeq,xRange,yRange,canvas,color='blue')__:

__point(x,y,radius,xRange,yRange,canvas,color='blue')__:

__bar(list,yRange,color,canvas)__:

# Statistics
__sum(list)__:

__mean(list)__:

__var(list)__:

__sd(list)__:

__sampleVar(list)__:

__sampleSd(list)__:

__cov(list1,list2)__:

__regression.linear(listX,listY)__:

__regression.exponential(listX,listY)__:

# Compute

# Signal
__fft(realSignal,fftSizeRef)__:

__ifft(freqSignal,fftSizeRef)__: