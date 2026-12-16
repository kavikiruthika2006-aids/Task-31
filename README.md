# Task-31
Internship
# Industry Check 2026 – Playwright E2E Testing Demo

## 📌 Project Overview

This project is a small TypeScript-based browser automation experiment developed as part of the **2026 Industry Research Assignment**.

The objective is to explore Playwright, understand end-to-end (E2E) testing, and practise testing real user journeys in a simulated Student Fee Management Portal.

The application allows users to search for students, view their fee payment status, and perform a simulated payment action.

**Important:** All payment operations are simulated. No real payment gateway, banking service, or financial transaction is connected.

---

## 🎯 Objectives

- Understand Playwright browser automation.
- Develop a simple student fee portal.
- Test important user interactions.
- Automate browser-level testing.
- Validate form inputs.
- Verify payment status updates.
- Explore automated testing for AI-assisted software development.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| TypeScript | Programming language |
| Playwright | Browser automation |
| HTML | Application structure |
| CSS | User interface styling |
| Node.js | Runtime environment |
| npm | Package management |

---

## ✨ Application Features

### 1. Student Search
- Search students using their names or student IDs.
- Display matching student records.
- Handle unavailable search results.

### 2. Fee Status
- Display student fee information.
- Show pending payment status.
- Display updated payment status.

### 3. Mock Payment
- Perform a simulated payment action.
- Update the fee status after successful simulation.
- No real money is transferred.

### 4. Input Validation
- Validate required fields.
- Display appropriate validation messages.
- Prevent invalid form submissions.

---

## 🧪 Automated Browser Tests

The project uses Playwright to test the following scenarios:

| Test | Description |
|---|---|
| Page Loading | Verify that the student fee portal loads successfully |
| Student Search | Verify that students can be searched |
| Pending Status | Verify that pending fee status is displayed |
| Mock Payment | Verify that simulated payment updates the status |
| Required Field Validation | Verify that empty required fields are rejected |

Tests include readable descriptions, assertions, and comments to make the automation easy to understand.

---

## 📁 Project Structure

```text
industry-check-playwright-demo/
│
├── README.md
├── package.json
├── package-lock.json
├── playwright.config.ts
├── tsconfig.json
│
├── src/
│   ├── index.html
│   ├── style.css
│   └── app.ts
│
├── tests/
│   └── student-fee-portal.spec.ts
│
└── playwright-report/
    └── index.html
```

*The structure above represents the intended project layout. Keep only files that are actually created.*

---

## ⚙️ Installation

### Prerequisites

- Node.js
- npm
- Visual Studio Code (recommended)

### Step 1: Navigate to the Project

```bash
cd industry-check-playwright-demo
```

### Step 2: Install Dependencies

```bash
npm install
```

### Step 3: Install Playwright Browsers

```bash
npx playwright install
```

---

## ▶️ Run the Application and Tests

Run the development application:

```bash
npm run dev
```

Run all browser tests:

```bash
npx playwright test
```

Run tests with a visible browser:

```bash
npx playwright test --headed
```

Open the HTML test report:

```bash
npx playwright show-report
```

---

## 📊 Test Results

Record the actual test execution results here.

| Test Scenario | Result |
|---|---|
| Page Loading | To be verified |
| Student Search | To be verified |
| Pending Fee Status | To be verified |
| Mock Payment | To be verified |
| Required Field Validation | To be verified |

**Test execution summary:** Update after running the complete Playwright test suite.

Do not report tests as passed unless they have actually executed successfully.

---

## 🔒 Safety and Security

- No real payment processing.
- No banking or financial service integration.
- No API keys or passwords stored in source code.
- Uses synthetic student information.
- Payment actions are completely simulated.
- Browser tests run against the local demo application.

---

## 💡 What I Learned

Through this experiment, I learned:

1. Introduction to Playwright and browser automation.
2. How to write TypeScript-based browser tests.
3. How to automate student search functionality.
4. How to verify UI status changes.
5. How to test form validation.
6. How to use assertions in automated testing.
7. How end-to-end testing improves application reliability.
8. How automated browser testing can validate AI-assisted application development.

---

## 🚀 Why Playwright?

Playwright was selected as the new learning skill based on the 2026 industry research assignment.

It helps developers test applications from the user's perspective by automating browser interactions.

Unlike unit testing, which focuses on individual functions or components, end-to-end testing verifies complete user journeys.

This makes Playwright useful for validating real application workflows.

---

## 📚 Next Learning Goals

- **Playwright:** Browser-level user journey testing.
- **Next.js / React Server Components:** Modern frontend architecture.
- **AI-agent workflows and code validation:** Reliable AI-assisted development.

---

## 🏁 Conclusion

This experiment demonstrates the fundamentals of browser-level end-to-end testing using TypeScript and Playwright.

The Student Fee Portal provides a simple environment to practise automated testing, validate user interactions, and understand how browser automation contributes to software quality.

**Assignment:** Industry Check 2026  
**Experiment:** Playwright E2E Testing  
**Application:** Student Fee Management Portal  
**Category:** AI-Assisted Software Development
