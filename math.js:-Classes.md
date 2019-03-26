# ComplexNumber

The `ComplexNumber` class provides useful methods for a complex number wrapped by a JavaScript object. To initiate a new ComplexNumber object, its constructor can be called.
```javascript
let z = new ComplexNumber(1,2);
```

The constructor has two parameters `constructor(re,im)`, each representing the real and imaginary part of the complex number respectively. A `ComplexNumber` class stores its value in two properties:
* `re`: real part of the complex number
* `im`: imaginary part of the complex number

The real and imaginary part can be accessed and assigned value to using JavaScript object convention.
```javascript
console.log(z.re);  // 1 in the console log
console.log(z.im);  // 2 in the console log
```

## Instance methods:
_NOTE_: '__this complex number__' in this section refers to the `ComplexNumber` object whose instance method is called.

__toString(type)__

`type` is optional. It sets the string output format for the complex number. There are three cases:
- `polar`: return the complex number in the polar form `re^iθ`
- `polarLatex`: return the complex number in the polar form with LaTeX format `re^{iθ}`
- any other value (default): return the complex number in the Cartesian form `a+bi`

__clone(other)__:

- Copy value from another complex number, which should be passed as the only argument for this method. This method also return the `ComplexNumber` object itself (after the value is copied).

__isEqual(other)__:

- Check if this complex number is equal to the complex number `other`. The method returns `true` if and only if both the real and imaginary parts are equal.

__conjugate()__:

- Return its conjugate complex as a new `ComplexNumber` object.

__inverse()__:

- Return its multiplicative inverse (or reciprocal) of the complex number as a new `ComplexNumber` object.

__magnitude()__:

- Return the magnitude of this complex number.

__arg()__:

- Return the argument (or phase angle) of this complex number.

__add(other)__:

- Return the sum of this complex number and the complex number `other`. The value of the complex number is unchanged.

__multiply(other)__:

- Return the product of this complex number and the complex number `other`. The value of the complex number is unchanged.

__sqrt()__:

- Return the two square roots of the complex number in an array.

__cbrt()__:

- Return the three cube roots of the complex number in an array.

## Static methods:

__static CLONE(number)__:

- Return a new ComplexNumber object with the same value as the ComplexNumber object `number`.

__static EQUAL(number1,number2)__:

- Return true if and only if `number1` and `number2` have the same value (real part and imaginary part). There is a small tolerance of `1e-12` to account for floating point rounding error. (i.e. if `Math.abs(number1-number2)<1e-12` returns true, the two numbers are taken to be equal.)

__static ADD(number1,number2)__:

- Return a new ComplexNumber object, whose value is the sum of the two arguments.

__static MULTIPLY(number1,number2)__:

- Return a new ComplexNumber object, whose value is the product of the two arguments.

__static CONJUGATE(number)__:

- Return the complex conjugate of the complex number `number`.

__static INVERSE(number)__:

- Return the inverse of the complex number `number`.

__static MAGNITUDE(number)__:

- Return the magnitude of the complex number `number`.

__static ARG(number)__:

- Return the argument of the complex number `number`.

__static SQRT(number)__:

- Return the two complex square roots of the complex number `number` in a JavaScript array.

__static CBRT(number)__:

- Return the three complex cube roots of the complex number `number` in a JavaScript array.

__static EXP(number)__:

- Return the natural exponential function `f(z)=exp(z)` evaluated at `z=number`.

__static POW(number1,number2)__:

- Return `number1` to the power of `number2`.

_NOTE_: instance methods `isEqual`, `add`, `multiply`, `conjugate`, `inverse`, `magnitude`, `arg`, `sqrt`, `cbrt` in fact call their respective static methods.

_NOTE 2_: most static methods (and their corresponding instance methods) can handle the normal `number` data type in JavaScript.

# Polynomial

The `Polynomial` class stores coefficients of a single-variable polynomial. 
```javascript
let poly = new Polynomial(1,2,3);
console.log(poly.toString());  // 3x^2 + 2x + 1 in console log
```

# Rational