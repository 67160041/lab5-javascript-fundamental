/************************\*************************

- JavaScript Fundamentals - All-in-One Example
  ************************\*************************/

/_ =================================================
2.1 Activity 1: Variables & Objects
================================================= _/
console.log("\n=== Activity 1: Person Object ===");

const student = {
firstName: "Alice",
lastName: "Smith",
age: 20,
gpa: 3.8,
courses: ["HTML", "CSS", "JavaScript"],
isActive: true,

    getFullName() {
        return `${this.firstName} ${this.lastName}`;
    },

    getInfo() {
        return `${this.getFullName()} | Age: ${this.age} | GPA: ${this.gpa}`;
    },

};

console.log(student.getInfo());
console.log("Courses:", student.courses.join(", "));

/_ =================================================
2.2 Activity 2: Functions & Factory Function
================================================= _/
console.log("\n=== Activity 2: Factory Function ===");

function createUser(firstName, lastName, age) {
const email = `${firstName}.${lastName}@example.com`.toLowerCase();

    return {
        firstName,
        lastName,
        age,
        email,

        getFullName() {
            return `${firstName} ${lastName}`;
        },
    };

}

const user = createUser("John", "Doe", 30);
console.log(user.getFullName(), "-", user.email);

/_ =================================================
2.2 Callback & Higher-Order Function
================================================= _/
console.log("\n=== Activity 2: Callback Function ===");

function processArray(arr, fn) {
const result = [];
for (const value of arr) {
result.push(fn(value));
}
return result;
}

const numbers = [1, 2, 3, 4, 5];
console.log("Double:", processArray(numbers, n => n \* 2));
console.log("Square:", processArray(numbers, n => n \*\* 2));

/_ =================================================
2.3 Activity 3: Control Flow & Short-Circuit
================================================= _/
console.log("\n=== Activity 3: Short-Circuit Evaluation ===");

const normalUser = { name: "John" };
const admin = null;

const displayName = admin?.name || normalUser.name || "Guest";
console.log("Display name:", displayName);

const profile = normalUser && normalUser.profile;
console.log("Profile:", profile);

/_ =================================================
2.3 Form Validation
================================================= _/
console.log("\n=== Activity 3: Form Validation ===");

function validate(form) {
const errors = [];

    if (!form.name?.trim()) errors.push("Name is required");
    else if (form.name.length < 3) errors.push("Name too short");

    if (!form.email?.includes("@")) errors.push("Invalid email");
    if (form.age < 18) errors.push("Must be 18+");
    if (!form.password || form.password.length < 6) errors.push("Password too short");
    if (!form.agreeToTerms) errors.push("Must accept terms");

    return {
        isValid: errors.length === 0,
        errors,
    };

}

console.log(
"Valid:",
validate({
name: "John Doe",
email: "john@example.com",
age: 25,
password: "secure123",
agreeToTerms: true,
})
);

console.log(
"Invalid:",
validate({
name: "Jo",
email: "invalid",
age: 15,
password: "123",
agreeToTerms: false,
})
);

/_ =================================================
2.4 Activity 4: Loops & Method Chaining
================================================= _/
console.log("\n=== Activity 4: Method Chaining ===");

const evenSquares = [1,2,3,4,5,6,7,8,9,10]
.filter(n => n % 2 === 0)
.map(n => `${n}²=${n*n}`)
.join(", ");

console.log("Even squares:", evenSquares);

const scores = [10, 20, 30, 40, 50];
const average = scores.reduce((a, b) => a + b, 0) / scores.length;
console.log("Average:", average);

/_ =================================================
2.4 Challenge: Student Grades
================================================= _/
console.log("\n=== Activity 4: Student Grades ===");

const students = [
{ name: "Alice", score: 95 },
{ name: "Bob", score: 75 },
{ name: "Charlie", score: 85 },
{ name: "Diana", score: 92 },
{ name: "Eve", score: 88 },
];

const classAverage =
students.reduce((sum, s) => sum + s.score, 0) / students.length;

const summary = students
.map(s => ({
...s,
grade: s.score >= 90 ? "A" : s.score >= 80 ? "B" : "C",
}))
.sort((a, b) => b.score - a.score);

console.log("Class average:", classAverage.toFixed(2));
summary.forEach(s =>
console.log(`${s.name}: ${s.score} (${s.grade})`)
);

/_ =================================================
2.5 Activity 5: Integration - Quiz App
================================================= _/
console.log("\n=== Activity 5: Quiz Application ===");

const quizzes = [
{ q: "5 + 3 = ?", options: ["8", "7", "6", "9"], answer: 0 },
{ q: "Capital of Thailand?", options: ["Phuket", "Bangkok"], answer: 1 },
{ q: "Largest planet?", options: ["Mars", "Earth", "Jupiter"], answer: 2 },
];

const results = quizzes.map((quiz, index) => {
const pick = Math.floor(Math.random() \* quiz.options.length);
return {
no: index + 1,
question: quiz.q,
userAnswer: quiz.options[pick],
correctAnswer: quiz.options[quiz.answer],
isCorrect: pick === quiz.answer,
};
});

results.forEach(r => {
console.log(
`Q${r.no}: ${r.question}\n Your answer: ${r.userAnswer}\n ${r.isCorrect ? "✅ CORRECT" : "❌ WRONG"}\n`
);
});

const correctCount = results.filter(r => r.isCorrect).length;
const score = (correctCount / results.length) \* 100;

let grade;
if (score >= 90) grade = "A";
else if (score >= 80) grade = "B";
else if (score >= 70) grade = "C";
else if (score >= 60) grade = "D";
else grade = "F";

console.log("Final score:", score.toFixed(1) + "%");
console.log("Grade:", grade);

const stats = results.reduce(
(acc, r) => {
acc[r.isCorrect ? "correct" : "incorrect"]++;
return acc;
},
{ correct: 0, incorrect: 0 }
);

console.log("Statistics:", stats);

console.log("\n✅ All activities completed!");
