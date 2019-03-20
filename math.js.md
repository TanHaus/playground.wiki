This is a math library I write for my own use. All of the math functions used in my web apps are written in this math.js library.

# Usage

math.js is located in `/libraries/math.js`. It is written as an ES6 module. To use math.js, you have to declare your main JavaScript script as a module in the HTML document.
```html
<script src="script.js" type="module"></script>
```
Then, you can import classes and functions from math.js using ES6 modules convention.
```javascript
\\ script.js
import { ComplexNumber, Calculus } from '../path/to/math.js';
let z = new ComplexNumber(1,2);
```

# Documentation

To view classes provided in math.js, please navigate to [math.js: Classes](https://github.com/gau-nernst/web-apps/wiki/math.js:-Classes)

To view modules provided in math.js, please navigate to [math.js: Functions](https://github.com/gau-nernst/web-apps/wiki/math.js:-Functions)