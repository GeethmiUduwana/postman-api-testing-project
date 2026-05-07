# 🧪 User API Testing Project (Postman + Newman)

This project demonstrates **API testing using Postman** and automated execution using **Newman CLI** with HTML reporting.

---

## 🌐 API Used

### ReqRes Public API
https://reqres.in/

---

## 🚀 Features Covered

- 📥 GET Users API Testing
- ➕ POST Create User
- ✏️ PUT Update User
- ❌ DELETE User
- ✅ Response validation using Postman test scripts
- 📊 HTML report generation using Newman

---

# 🛠️ Tech Stack

- Postman
- Newman (CLI)
- Node.js

---

## 📂 Project Structure

```bash
postman-api-testing-project
│
├── collection/
│   └── User API Testing.postman_collection.json
│
├── newman/
│   └── User API Testing-<timestamp>.html
│
├── reports/
│
└── README.md
```

---

# ⚙️ Setup & Installation

## 1️⃣ Install Node.js

Download:
https://nodejs.org/

---

## 2️⃣ Install Newman

```bash
npm install -g newman
```

---

## 3️⃣ Install HTML Reporter

```bash
npm install -g newman-reporter-htmlextra
```

---

# ▶️ Run Tests

```bash
newman run "collection/User API Testing.postman_collection.json" -r htmlextra
```

---

# 📊 View Report

Newman automatically creates reports inside:

```bash
newman/
```

Open report folder:

```bash
start newman
```

Or open a specific report:

```bash
start "newman/User API Testing-2026-05-06-07-08-56.html"
```

---

# 📈 Test Scenarios

## ✅ GET Users

- Validate status code 200
- Validate users exist

## ✅ POST User

- Validate status code 201

## ✅ PUT User

- Validate status code 200

## ✅ DELETE User

- Validate status code 204

---

# 🎯 Key Learnings

- Writing API test scripts using `pm.test()`
- Handling headers and API requests
- Automating API execution using Newman
- Generating professional HTML reports
- Structuring Postman collections

---

# 💼 Use Case

This project was developed for **QA Internship preparation** to demonstrate:

- Practical API testing skills
- Automation using CLI tools
- Real-world testing scenarios

---

# 🔥 CV Line

```text
Performed API testing using Postman and automated execution using Newman with HTML reporting.
```

---

# 🚀 Future Improvements

- Add environment files
- Add negative test cases
- Integrate with CI/CD pipelines
- Add automated GitHub Actions workflow

---

# 👩‍💻 Author

### Geethmi Sandunika Uduwana

QA & Automation Enthusiast | IT Undergraduate

---

🔥 This project demonstrates practical API testing and automation skills suitable for QA internship portfolios.
