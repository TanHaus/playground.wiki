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

Copy value from another complex number, which should be passed as the only argument for this method. This method also return the `ComplexNumber` object itself (after the value is copied).

__isEqual(other)__:

Check if this complex number is equal to the complex number `other`. The method returns `true` if and only if both the real and imaginary parts are equal.

__conjugate()__:

Return its conjugate complex as a new `ComplexNumber` object.

__inverse()__:

Return its multiplicative inverse (or reciprocal) of the complex number as a new `ComplexNumber` object.

__magnitude()__:

Return the magnitude of this complex number.

__arg()__:

Return the argument (or phase angle) of this complex number.

__add(other)__:

Return the sum of this complex number and the complex number `other`. The value of the complex number is unchanged.

__multiply(other)__:

Return the product of this complex number and the complex number `other`. The value of the complex number is unchanged.

__scale(scalar)__:

Return this complex number scaled by the real number `scalar`. The value of the complex number is unchanged

## Static methods:

# Polynomial

The `Polynomial` class stores coefficients of a single-variable polynomial. 
```javascript
let poly = new Polynomial(1,2,3);
console.log(poly.toString());  // 3x^2 + 2x + 1 in console log
```

# Rational