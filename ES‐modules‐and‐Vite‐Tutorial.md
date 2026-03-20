# ES Modules and Their Connection with the Vite Framework

## Introduction

Modern JavaScript applications require better organization and scalability. As projects grow larger, writing all code in a single file becomes difficult to maintain.

To solve this problem, JavaScript introduced **ES Modules (ECMAScript Modules)**, which allow developers to split code into separate files and reuse functionality across the application.

Modern development tools such as **Vite** make extensive use of ES Modules to provide faster development environments and optimized builds.

### This tutorial explains:
- What ES Modules are  
- How ES Modules work  
- Why they are important  
- How the Vite framework uses ES Modules  

---

## 1. What are ES Modules?

**ES Modules (ECMAScript Modules)** are the official module system for JavaScript introduced in **ES6**.

They allow developers to:
- Export functions, variables, or classes from a file  
- Import them into another file  
- Organize code into reusable modules  

Each module runs in its own scope, which helps prevent global variable conflicts.

---

## 2. Why Modules are Important

Before ES Modules, JavaScript used global scripts.

### Example:
```html
<script src="file1.js"></script>
<script src="file2.js"></script>
```

### Problems:
- Global variable conflicts  
- Script loading order issues  
- Difficult to maintain large apps  
- Hard to reuse code  

---

## 3. Exporting in ES Modules

### Named exports:
```javascript
// math.js
export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}
```

### Default export:
```javascript
export default function multiply(a, b) {
  return a * b;
}
```

## 4. Importing in ES Modules

To use functions from another module, we import them.

### Named import:
```javascript
import { add, subtract } from "./math.js";

console.log(add(2, 3));
```

### Default import:
```javascript
import multiply from "./math.js";
```