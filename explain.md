# JavaScript Fundamentals - Code Explanation

เอกสารนี้อธิบายการทำงานของโค้ดในแต่ละ Activity พร้อมแสดงผลลัพธ์

---

## 2.1 Activity 1: Variables & Data Types

### 6. Challenge: Create a Person Object

📁 **ไฟล์:** [01-variables.js](./01-variables.js#L97-L119)

#### โค้ด

```javascript
const student = {
  firstName: "Alice",
  lastName: "Smith",
  age: 20,
  gpa: 3.8,
  courses: ["HTML", "CSS", "JavaScript"],
  isActive: true,
  // Method (function in object)
  getFullName: function () {
    return `${this.firstName} ${this.lastName}`;
  },
  getInfo: function () {
    return `${this.getFullName()}, Age: ${this.age}, GPA: ${this.gpa}`;
  },
};
console.log("Student object:");
console.log(student);
console.log("Full name:", student.getFullName());
console.log("Info:", student.getInfo());
console.log("Courses:", student.courses.join(", "));
```

#### ผลลัพธ์ที่ได้

```
--- Challenge: Person Object ---
Student object:
{
  firstName: 'Alice',
  lastName: 'Smith',
  age: 20,
  gpa: 3.8,
  courses: [ 'HTML', 'CSS', 'JavaScript' ],
  isActive: true,
  getFullName: [Function: getFullName],
  getInfo: [Function: getInfo]
}
Full name: Alice Smith
Info: Alice Smith, Age: 20, GPA: 3.8
Courses: HTML, CSS, JavaScript
```

#### อธิบายการทำงาน

| ขั้นตอน              | คำอธิบาย                                                                                  |
| -------------------- | ----------------------------------------------------------------------------------------- |
| **สร้าง Object**     | ใช้ `const student = {...}` เพื่อสร้าง object ที่เก็บข้อมูลนักศึกษา                       |
| **Properties**       | เก็บข้อมูล `firstName`, `lastName`, `age`, `gpa`, `courses` (array), `isActive` (boolean) |
| **Methods**          | `getFullName()` และ `getInfo()` เป็น function ภายใน object                                |
| **this keyword**     | ใช้ `this` เพื่ออ้างถึง object ปัจจุบัน เช่น `this.firstName` หมายถึง `student.firstName` |
| **Template Literal** | ใช้ `` `${...}` `` เพื่อแทรกค่าตัวแปรลงใน string                                          |
| **Array.join()**     | `courses.join(", ")` รวม array เป็น string โดยคั่นด้วย ", "                               |

---

## 2.2 Activity 2: Functions & Arrow Functions

### 8. Returning Objects

📁 **ไฟล์:** [02-functions.js](./02-functions.js#L101-L122)

#### โค้ด

```javascript
function createUser(firstName, lastName, age) {
  return {
    firstName, // shorthand for firstName: firstName
    lastName,
    age,
    email: `${firstName.toLowerCase()}.${lastName.toLowerCase()}@example.com`,
    getFullName() {
      return `${this.firstName} ${this.lastName}`;
    },
    getAge() {
      return this.age;
    },
  };
}
console.log("\nReturning Objects:");
const newUser = createUser("John", "Doe", 30);
console.log(newUser);
console.log("Email:", newUser.email);
console.log("Full name:", newUser.getFullName());
```

#### ผลลัพธ์ที่ได้

```
---Returning Objects---
{
  firstName: 'John',
  lastName: 'Doe',
  age: 30,
  email: 'john.doe@example.com',
  getFullName: [Function: getFullName],
  getAge: [Function: getAge]
}
Email: john.doe@example.com
Full name: John Doe
```

#### อธิบายการทำงาน

| ขั้นตอน                | คำอธิบาย                                                    |
| ---------------------- | ----------------------------------------------------------- |
| **Factory Function**   | `createUser()` เป็น function ที่สร้างและ return object ใหม่ |
| **Property Shorthand** | `firstName` แทน `firstName: firstName` (ES6 feature)        |
| **Method Shorthand**   | `getFullName() {...}` แทน `getFullName: function() {...}`   |
| **Computed Property**  | สร้าง `email` โดยคำนวณจาก parameters                        |
| **toLowerCase()**      | แปลงตัวอักษรเป็นตัวพิมพ์เล็กสำหรับ email                    |

---

### 9. Function as Parameter (Callback)

📁 **ไฟล์:** [02-functions.js](./02-functions.js#L124-L139)

#### โค้ด

```javascript
function processArray(arr, callback) {
  const result = [];
  for (const item of arr) {
    result.push(callback(item));
  }
  return result;
}
const numbers = [1, 2, 3, 4, 5];
const doubled = processArray(numbers, (x) => x * 2);
const squared = processArray(numbers, (x) => x * x);
console.log("\nCallback Function:");
console.log("Original:", numbers);
console.log("Doubled:", doubled);
console.log("Squared:", squared);
```

#### ผลลัพธ์ที่ได้

```
---Callback Function---
Original: [ 1, 2, 3, 4, 5 ]
Doubled: [ 2, 4, 6, 8, 10 ]
Squared: [ 1, 4, 9, 16, 25 ]
```

#### อธิบายการทำงาน

```mermaid
flowchart LR
    A["[1, 2, 3, 4, 5]"] --> B[processArray]
    C["(x) => x * 2"] --> B
    B --> D["[2, 4, 6, 8, 10]"]
```

| ขั้นตอน                   | คำอธิบาย                                                             |
| ------------------------- | -------------------------------------------------------------------- |
| **Higher-Order Function** | `processArray` รับ function เป็น parameter                           |
| **Callback**              | `(x) => x * 2` เป็น callback function ที่ถูกเรียกใช้กับแต่ละ element |
| **for...of loop**         | วนลูปผ่านแต่ละ item ใน array                                         |
| **push()**                | เพิ่มผลลัพธ์จาก callback เข้าไปใน result array                       |
| **Arrow Function**        | ใช้ `=>` syntax สำหรับ callback ที่สั้นกระชับ                        |

---

## 2.3 Activity 3: Control Flow & Logic

### 5. Short-Circuit Evaluation

📁 **ไฟล์:** [03-control-flow.js](./03-control-flow.js#L75-L94)

#### โค้ด

```javascript
console.log("\nShort-Circuit Evaluation:");
const user = { name: "John", age: 25 };
const admin = null;

// OR: use default value
const userName = admin?.name || user.name || "Anonymous";
console.log("User name:", userName);

// AND: check before accessing
const userProfile = user && user.profile;
console.log("User profile:", userProfile);
```

#### ผลลัพธ์

```
Short-Circuit Evaluation:
User name: John
User profile: undefined
```

#### อธิบายการทำงาน

```mermaid
flowchart TD
    A["admin?.name"] -->|null → undefined| B{"undefined คือ falsy"}
    B -->|ใช่| C["user.name"]
    C -->|'John' คือ truthy| D["ผลลัพธ์: 'John'"]
```

| ขั้นตอน                    | คำอธิบาย                                                                 |
| -------------------------- | ------------------------------------------------------------------------ | --- | -------------------------------------------------- |
| **Optional Chaining (?.)** | `admin?.name` ถ้า `admin` เป็น null จะ return `undefined` แทนที่จะ error |
| **OR (\|\|)**              | หยุดที่ค่าแรกที่เป็น truthy และ return ค่านั้น                           |
| **AND (&&)**               | หยุดที่ค่าแรกที่เป็น falsy และ return ค่านั้น                            |
| **Default Value**          | ใช้ `                                                                    |     | ` เพื่อกำหนดค่า default เมื่อค่าก่อนหน้าเป็น falsy |
| **Short-Circuit**          | JavaScript หยุดประเมินค่าทันทีเมื่อรู้ผลลัพธ์แล้ว                        |

---

### 7. Form Validation

📁 **ไฟล์:** [03-control-flow.js](./03-control-flow.js#L117-L165)

#### โค้ด

```javascript
function validateRegistration(formData) {
  const errors = [];

  // Validate name
  if (!formData.name || formData.name.trim() === "") {
    errors.push("Name is required");
  } else if (formData.name.length < 3) {
    errors.push("Name must be at least 3 characters");
  }

  // Validate email
  if (!formData.email || formData.email.indexOf("@") === -1) {
    errors.push("Valid email is required");
  }

  // Validate age
  if (!formData.age || formData.age < 18) {
    errors.push("Must be 18 or older");
  }

  // Validate password
  if (!formData.password || formData.password.length < 6) {
    errors.push("Password must be at least 6 characters");
  }

  // Check if agree to terms
  if (!formData.agreeToTerms) {
    errors.push("Must agree to terms");
  }

  return {
    isValid: errors.length === 0,
    errors: errors,
  };
}

const validUser = {
  name: "John Doe",
  email: "john@example.com",
  age: 25,
  password: "securepass123",
  agreeToTerms: true,
};

const invalidUser = {
  name: "Jo",
  email: "invalidemail",
  age: 15,
  password: "pass",
  agreeToTerms: false,
};

console.log("Valid user:", validateRegistration(validUser));
console.log("Invalid user:", validateRegistration(invalidUser));
```

#### ผลลัพธ์ที่ได้

```
Form Validation:
Valid user: { isValid: true, errors: [] }
Invalid user: {
  isValid: false,
  errors: [
    'Name must be at least 3 characters',
    'Valid email is required',
    'Must be 18 or older',
    'Password must be at least 6 characters',
    'Must agree to terms'
  ]
}
```

#### อธิบายการทำงาน

| ขั้นตอน                 | คำอธิบาย                                                     |
| ----------------------- | ------------------------------------------------------------ |
| **Array สำหรับ errors** | สร้าง array ว่างเพื่อเก็บ error messages                     |
| **Validation Rules**    | ตรวจสอบแต่ละ field ตามเงื่อนไขที่กำหนด                       |
| **trim()**              | ลบ whitespace หน้า-หลัง string                               |
| **indexOf()**           | ตรวจหาตัวอักษร "@" ใน email                                  |
| **push()**              | เพิ่ม error message เข้าไปใน array                           |
| **Return Object**       | return object ที่มี `isValid` (boolean) และ `errors` (array) |

---

## 2.4 Activity 4: Loops & Array Methods

### 9. Chaining Methods

📁 **ไฟล์:** [04-loops.js](./04-loops.js#L85-L98)

#### โค้ด

```javascript
console.log("\nMethod chaining:");
const data = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

// Filter even > map to string > join
const evenStrings = data
  .filter((n) => n % 2 === 0) // [2, 4, 6, 8, 10]
  .map((n) => `${n}²=${n * n}`) // ["2²=4", "4²=16", ...]
  .join(", "); // "2²=4, 4²=16, ..."
console.log("Even numbers squared:", evenStrings);

// Calculate average with reduce and length
const numbers2 = [10, 20, 30, 40, 50];
const average = numbers2.reduce((sum, n) => sum + n, 0) / numbers2.length;
console.log("Average:", average);
```

#### ผลลัพธ์ที่ได้

```
Method chaining:
Even numbers squared: 2²=4, 4²=16, 6²=36, 8²=64, 10²=100
Average: 30
```

#### อธิบายการทำงาน

```mermaid
flowchart LR
    A["[1,2,3,4,5,6,7,8,9,10]"] --> B["filter()"]
    B -->|เลขคู่| C["[2,4,6,8,10]"]
    C --> D["map()"]
    D -->|แปลงเป็น string| E["['2²=4','4²=16',...]"]
    E --> F["join()"]
    F -->|รวมด้วย ', '| G["'2²=4, 4²=16, ...'"]
```

| ขั้นตอน      | คำอธิบาย                                           |
| ------------ | -------------------------------------------------- |
| **filter()** | กรองเฉพาะเลขคู่ (`n % 2 === 0`)                    |
| **map()**    | แปลง array เป็น format `"n²=n*n"`                  |
| **join()**   | รวม array elements เป็น string เดียว               |
| **reduce()** | รวมค่าทั้งหมดใน array เป็นค่าเดียว (ผลรวม)         |
| **Chaining** | เรียก method ต่อเนื่องกันโดยไม่ต้องสร้างตัวแปรใหม่ |

---

### 10. Challenge: Student Grades

📁 **ไฟล์:** [04-loops.js](./04-loops.js#L100-L135)

#### โค้ด

```javascript
const students = [
  { name: "Alice", score: 95 },
  { name: "Bob", score: 75 },
  { name: "Charlie", score: 85 },
  { name: "Diana", score: 92 },
  { name: "Eve", score: 88 },
];

// 1. Get all names
const names = students.map((s) => s.name);
console.log("Names:", names.join(", "));

// 2. Filter high scorers (>= 85)
const highScorers = students.filter((s) => s.score >= 85);
console.log(
  "High scorers:",
  highScorers.map((s) => `${s.name} (${s.score})`).join(", ")
);

// 3. Calculate class average
const classAverage =
  students.reduce((sum, s) => sum + s.score, 0) / students.length;
console.log("Class average:", classAverage.toFixed(2));

// 4. Find top scorer
const topScorer = students.reduce((top, s) => (s.score > top.score ? s : top));
console.log("Top scorer:", `${topScorer.name} (${topScorer.score})`);

// 5. Create summary
const summary = students
  .map((s) => ({
    ...s,
    grade: s.score >= 90 ? "A" : s.score >= 80 ? "B" : "C",
  }))
  .sort((a, b) => b.score - a.score);
console.log("Summary (sorted):");
summary.forEach((s) => console.log(` ${s.name}: ${s.score} (${s.grade})`));
```

#### ผลลัพธ์ที่ได้

```
Challenge: Student Analysis
Students: [
  { name: 'Alice', score: 95 },
  { name: 'Bob', score: 75 },
  { name: 'Charlie', score: 85 },
  { name: 'Diana', score: 92 },
  { name: 'Eve', score: 88 }
]
Names: Alice, Bob, Charlie, Diana, Eve
High scorers: Alice (95), Charlie (85), Diana (92), Eve (88)
Class average: 87.00
Top scorer: Alice (95)
Summary (sorted):
 Alice: 95 (A)
 Diana: 92 (A)
 Eve: 88 (B)
 Charlie: 85 (B)
 Bob: 75 (C)
```

#### อธิบายการทำงาน

| Method           | การใช้งาน                            | ผลลัพธ์                 |
| ---------------- | ------------------------------------ | ----------------------- |
| **map()**        | ดึงเฉพาะ `name` จากแต่ละ object      | `["Alice", "Bob", ...]` |
| **filter()**     | กรอง students ที่ score >= 85        | เฉพาะคนที่ผ่านเกณฑ์     |
| **reduce()**     | รวม score ทั้งหมด แล้วหารด้วยจำนวน   | ค่าเฉลี่ย 87.00         |
| **reduce() (2)** | หา student ที่มี score สูงสุด        | Alice (95)              |
| **Spread (...)** | คัดลอก object และเพิ่ม property ใหม่ | เพิ่ม `grade`           |
| **Ternary**      | กำหนด grade ตามเงื่อนไข              | A/B/C                   |
| **sort()**       | เรียงลำดับจากมากไปน้อย               | Alice → Bob             |

---

## 2.5 Activity 5: Integration - Quiz Application

📁 **ไฟล์:** [05-integration.js](./05-integration.js)

#### โค้ด

```javascript
// Quiz data
const quizzes = [
  {
    question: "What is 5 + 3?",
    options: ["8", "7", "6", "9"],
    correctAnswer: 0,
  },
  {
    question: "What is the capital of Thailand?",
    options: ["Phuket", "Bangkok", "Chiang Mai", "Pattaya"],
    correctAnswer: 1,
  },
  // ... more questions
];

// Quiz results
let results = [];

// Process each quiz
quizzes.forEach((quiz, index) => {
  const userAnswer = Math.floor(Math.random() * 4); // จำลองการทำ quiz
  const isCorrect = userAnswer === quiz.correctAnswer;
  results.push({
    questionNum: index + 1,
    question: quiz.question,
    userAnswer: quiz.options[userAnswer],
    correctAnswer: quiz.options[quiz.correctAnswer],
    isCorrect: isCorrect,
  });
});

// Calculate score
const correctCount = results.filter((r) => r.isCorrect).length;
const score = (correctCount / results.length) * 100;

// Grade assignment
let grade;
if (score >= 90) grade = "A";
else if (score >= 80) grade = "B";
else if (score >= 70) grade = "C";
else if (score >= 60) grade = "D";
else grade = "F";

// Statistics using reduce
const byCorrectness = results.reduce(
  (acc, r) => {
    acc[r.isCorrect ? "correct" : "incorrect"]++;
    return acc;
  },
  { correct: 0, incorrect: 0 }
);
```

#### ผลลัพธ์ (ตัวอย่าง - ผลลัพธ์จะเปลี่ยนทุกครั้งเพราะใช้ random)

```
🎯 === QUIZ APPLICATION === 🎯

QUIZ RESULTS:
────────────────────────────────────────────────────────────
Q1: What is 5 + 3?
 Your answer: 9
 Correct answer: 8
 ❌ WRONG

Q2: What is the capital of Thailand?
 Your answer: Bangkok
 ✅ CORRECT

Q3: What is the largest planet?
 Your answer: Jupiter
 ✅ CORRECT
...

────────────────────────────────────────────────────────────
FINAL SCORE: 2/5 (40.0%)
GRADE: F

FEEDBACK:
💪 Keep practicing. You'll improve!

📊 STATISTICS:
Total questions: 5
Correct: 2
Incorrect: 3
Success rate: 40.0%

Answer breakdown:
 ✅ Correct: 2
 ❌ Incorrect: 3

✅ All activities completed!
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

#### อธิบายการทำงาน

```mermaid
flowchart TD
    A[Quiz Data Array] --> B["forEach()"]
    B --> C[จำลองคำตอบ Random]
    C --> D{ตรวจคำตอบ}
    D -->|ถูก| E["isCorrect: true"]
    D -->|ผิด| F["isCorrect: false"]
    E --> G[push to results]
    F --> G
    G --> H["filter() นับถูก"]
    H --> I[คำนวณ %]
    I --> J["if/else ตัดเกรด"]
    J --> K["reduce() สถิติ"]
    K --> L[แสดงผลลัพธ์]
```

| ส่วนประกอบ            | Concepts ที่ใช้                       |
| --------------------- | ------------------------------------- |
| **Quiz Data**         | Array of Objects, Properties          |
| **Process Quiz**      | forEach(), Random, Comparison         |
| **Results**           | push(), Object creation               |
| **Score Calculation** | filter(), length, percentage          |
| **Grading**           | if/else statements                    |
| **Feedback**          | Conditional statements                |
| **Statistics**        | reduce() to count, Object accumulator |
| **Display**           | Template literals, String methods     |

---

## สรุป Concepts ที่ใช้ในแต่ละ Activity

| Activity            | Concepts                                                         |
| ------------------- | ---------------------------------------------------------------- |
| **1. Variables**    | Object, Methods, `this`, Template Literals                       |
| **2. Functions**    | Factory Function, Shorthand, Callback, Higher-Order Function     |
| **3. Control Flow** | Short-Circuit, Optional Chaining, Form Validation                |
| **4. Loops**        | map(), filter(), reduce(), Method Chaining, sort()               |
| **5. Integration**  | รวมทุก Concepts: Arrays, Objects, Functions, Control Flow, Loops |
