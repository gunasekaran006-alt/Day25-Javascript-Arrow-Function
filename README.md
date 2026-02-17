# JavaScript Essentials: Arrow Functions & Advanced Patterns

This repository contains practical implementations and real-time scenarios for modern JavaScript (ES6+) concepts. It is designed to help developers understand the transition from traditional functions to more concise and powerful functional patterns.

## 🚀 Key Concepts Covered

### 1. Arrow Functions (`=>`)
- Comparison between **Traditional Functions** and **Arrow Functions**.
- Understanding **Implicit Returns** for single-line logic.
- Syntax simplification for cleaner code.

### 2. Callback Functions
- Implementing functional dependencies where one function is passed as an argument to another.
- **Real-time Scenario:** A simulated **UPI Payment System** where a bank server validates transactions via callbacks.

### 3. Function Currying
- Advanced functional programming technique where a function returns another function.
- **Real-time Scenario:** A dynamic **Notification System** that generates specific messages for Email and Mobile OTPs based on the initial configuration.

## 🛠️ How to Run
1. Clone this repository.
2. Open `index.html` in any web browser.
3. Open the **Browser Console** (F12 > Console) to see the output of various logic patterns.

## 📝 Code Snippets Preview

### Currying Example:
```javascript
const sendNotification = (type) => (message) => {
    return type === "email" ? `Email Sent: ${message}` : `OTP Sent: ${message}`;
};