
# **🏆 Competitive Math Toolkit** 🚀  

_A high-performance math library optimized for competitive programming._  

![npm](https://img.shields.io/npm/v/competitive-math-toolkit)  
![license](https://img.shields.io/github/license/apurva313/competitive-math-toolkit)  
![stars](https://img.shields.io/github/stars/apurva313/competitive-math-toolkit?style=social)  

---

## **📌 Features**  

✔️ Number Theory: GCD, LCM, Modular Exponentiation, Modular Inverse, Prime Sieve, Chinese Remainder Theorem  
✔️ Combinatorics: Factorial, nCr (Combinations), nPr (Permutations), Catalan Numbers  
✔️ Matrix Exponentiation: Fast Fibonacci, Solving Recurrence Relations  
✔️ Graph Math: Eulerian Path Detection  
✔️ Optimized for **O(log n) and O(1)** operations wherever possible  

---

## **📦 Installation**  

To install the package, use **npm**:  

```sh
npm install competitive-math-toolkit
```

or **yarn**:  

```sh
yarn add competitive-math-toolkit
```

---

## **🔰 Usage**  

### **Number Theory**  

```js
const mathToolkit = require("competitive-math-toolkit");

console.log(mathToolkit.gcd(36, 60)); // Output: 12
console.log(mathToolkit.lcm(12, 15)); // Output: 60
console.log(mathToolkit.modExp(2, 10, 1000000007)); // Output: 1024
console.log(mathToolkit.isPrime(13)); // Output: true
console.log(mathToolkit.primeFactorization(60)); // Output: [2, 2, 3, 5]
console.log(mathToolkit.sieve(50)); // Output: [2, 3, 5, 7, 11, ...]
console.log(mathToolkit.chineseRemainderTheorem([3, 5, 7], [2, 3, 2])); // Output: 23
```

---

### **Combinatorics**  

```js
console.log(mathToolkit.factorial(5)); // Output: 120
console.log(mathToolkit.nCr(5, 2)); // Output: 10
console.log(mathToolkit.nPr(5, 2)); // Output: 20
```

---

### **Matrix Exponentiation**  

```js
console.log(mathToolkit.nthFibonacci(10)); // Output: 55
```

---

### **Graph Math**  

```js
const graph = {
  A: ["B", "C"],
  B: ["A", "D"],
  C: ["A", "D"],
  D: ["B", "C"],
};
console.log(mathToolkit.countEulerianPaths(graph)); // Output: true
```

---

### **Bitwise Operations**  

```js
console.log(mathToolkit.and(5, 3)); // Output: 1
console.log(mathToolkit.or(5, 3)); // Output: 7
console.log(mathToolkit.xor(5, 3)); // Output: 6
console.log(mathToolkit.binaryToDecimal("1010")); // Output: 10
console.log(mathToolkit.decimalToBinary(10)); // Output: "1010"
```

---

## **📜 API Reference**  

| Function | Description |
|----------|------------|
| `gcd(a, b)` | Computes the Greatest Common Divisor of `a` and `b`. |
| `lcm(a, b)` | Computes the Least Common Multiple of `a` and `b`. |
| `modExp(base, exp, mod)` | Computes `(base^exp) % mod` efficiently. |
| `modInverse(a, mod)` | Finds the modular inverse of `a` under `mod`. |
| `sieve(n)` | Returns all prime numbers up to `n`. |
| `isPrime(n)` | Checks if `n` is a prime number. |
| `primeFactorization(n)` | Returns the prime factorization of `n`. |
| `factorial(n)` | Computes `n!` (factorial of `n`). |
| `nCr(n, r)` | Computes combinations (`nCr`). |
| `nPr(n, r)` | Computes permutations (`nPr`). |
| `modAdd(a, b, m)` | Computes `(a + b) % m`. |
| `modSubtract(a, b, m)` | Computes `(a - b) % m`. |
| `modMultiply(a, b, m)` | Computes `(a * b) % m`. |
| `modInverse(a, m)` | Computes the modular inverse of `a` under `m`. |
| `nthFibonacci(n)` | Finds the `n`th Fibonacci number. |
| `countEulerianPaths(graph)` | Checks if a given graph has an Eulerian path. |
| `chineseRemainderTheorem(num, rem)` | Solves a system of simultaneous congruences. |

---

## **⚡ Performance**  

- Most operations are **O(log N)** for efficiency.  
- **Matrix exponentiation** speeds up Fibonacci and recurrence relations.  
- Uses **modular arithmetic** for safe computation.  

---

## **🛠️ Running Tests**  

You can run unit tests using:  

```sh
npm test
```

---

## **📝 License**  

This project is licensed under the **MIT License**.  

---

## **🌟 Contributing**  

Feel free to **contribute**, **report issues**, or **request new features**!  

1. Fork the repository.  
2. Create a new branch: `git checkout -b feature-new-feature`  
3. Commit changes: `git commit -m "Added a new feature"`  
4. Push and submit a PR!  

---

## **🚀 Future Enhancements**  

- ✅ Add **big integer support**  
- ✅ Implement **fast polynomial calculations**  
- ✅ Provide **TypeScript support**  

---

## **👨‍💻 Author**  

Developed by **Apurva Kumar** 🚀  
[GitHub](https://github.com/apurva313) | [LinkedIn](https://linkedin.com/in/apurva313)  
