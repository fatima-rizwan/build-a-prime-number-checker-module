 <div align="center">

# 🔢 Prime Number Checker Module

**A simple and lightweight JavaScript module to check whether a number is prime.**

![JavaScript](https://img.shields.io/badge/JavaScript-ES6-yellow?style=for-the-badge&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-CommonJS-green?style=for-the-badge&logo=node.js&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

</div>

---

## 📌 About The Project

The **Prime Number Checker Module** is a Node.js module that determines whether a given number is prime or not.

It uses an efficient mathematical approach to check divisibility and exports the `isPrime()` function using CommonJS.

Built as part of the **freeCodeCamp Back End Development and APIs Certification**.

## ✨ Features

- Check whether a number is prime.
- Returns `true` for prime numbers.
- Returns `false` for non-prime numbers.
- Efficient divisibility checking up to the square root of the number.
- Reusable function exported through CommonJS.

## 🛠️ Technologies Used

<div align="center">

| Technology | Purpose |
|:---:|:---:|
| JavaScript | Core programming |
| Node.js | JavaScript runtime |
| CommonJS | Module exporting |
| npm | Package configuration |

</div>

## 📂 Project Structure

```text
build-a-prime-number-checker-module/
│
├── index.js
├── package.json
└── README.md
```

## 🚀 Usage

```javascript
const { isPrime } = require('./index');

console.log(isPrime(7));  // true
console.log(isPrime(10)); // false
console.log(isPrime(1));  // false
```

## 🧠 How It Works

1. Numbers less than or equal to 1 are not prime.
2. The function checks divisibility from 2 up to the square root of the number.
3. If a divisor is found, it returns `false`.
4. If no divisor is found, it returns `true`.

## 🎓 Certification

<div align="center">

**freeCodeCamp — Back End Development and APIs**

Completed as part of the certification curriculum.

</div>

---

<div align="center">

**Made with ❤️ by Fatima Rizwan**

[GitHub Profile](https://github.com/fatima-rizwan) · [Project Repository](https://github.com/fatima-rizwan/build-a-prime-number-checker-module)

</div>
