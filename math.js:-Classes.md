# ComplexNumber

The `ComplexNumber` class provides useful methods for a complex number wrapped by a JavaScript object. To initiate a new ComplexNumber object, its constructor can be used.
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

- Instance methods:
    - toString():
        - return: a+bi
    - clone(other):
        - description: copy value 
        - other: a ComplexNumber object
        - return: 
- Static methods:

# Polynomial

The `Polynomial` class stores coefficients of a single-variable polynomial. 
```javascript
let poly = new Polynomial(1,2,3);
console.log(poly.toString());  // 3x^2 + 2x + 1 in console log
```

# Rational