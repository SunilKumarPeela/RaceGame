## 🏁 Race Day

Assigns a race number and start time based on **age** and **early registration** status.

---

### 📜 Description
- Adults (>18) who registered early: race at **9:30 am** and get race numbers ≥ 1000.
- Adults (>18) who did not register early: race at **11:00 am**.
- Youth (<18): race at **12:30 pm**.
- Exactly 18: see the registration desk.

---

### 💻 Code
```javascript
/*
 🏁 Race Day
 -----------
 Rules:
 - Adults (age > 18) who registered early race at 9:30 am.
 - Adults who did NOT register early race at 11:00 am.
 - Youth (age < 18) race at 12:30 pm.
 - Exactly 18 years old: see the registration desk.
*/

let raceNumber = Math.floor(Math.random() * 1000);

// Change these two variables to test different scenarios
const runnerAge = 25;         // Example: 16, 18, 25
const registeredEarly = true; // true or false

// Adults who registered early get 1000 added to race number
if (runnerAge > 18 && registeredEarly) {
  raceNumber += 1000;
}

// Decide race time
if (runnerAge > 18 && registeredEarly) {
  console.log(`Runner #${raceNumber}: You will race at 9:30 am.`);
} else if (runnerAge > 18 && !registeredEarly) {
  console.log(`Runner #${raceNumber}: You will race at 11:00 am.`);
} else if (runnerAge < 18) {
  console.log(`Runner #${raceNumber}: You will race at 12:30 pm.`);
} else {
  // Exactly 18 years old
  console.log(`Runner #${raceNumber}: Please see the registration desk.`);
}
```

---

### 📦 Example Output
```
Runner #1045: You will race at 9:30 am.
```

Another possible run:
```
Runner #345: You will race at 12:30 pm.
```

---

### 🎯 Skills Learned
- Random number generation (`Math.random()` & `Math.floor()`)
- Conditional logic with `if` / `else if` / `else`
- Combining boolean and comparison operators
