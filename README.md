# OrangeHRM Manual Testing Project

A structured manual test project for the [OrangeHRM Demo Site](https://opensource-demo.orangehrmlive.com/), covering test planning, test case design, test execution, and bug reporting.

---

## Project Overview

This project documents the end-to-end manual testing effort performed on the OrangeHRM open-source HR management application. It includes a test plan, detailed test cases, execution results, and a bug report — all following standard QA documentation practices.

---

## Repository Structure

```
orange_hrm/
├── test_plan/
│   └── OrangeHRM_TestPlan.doc               # Test plan document
├── test_cases/
│   └── OrangeHRM-TestCase.xlsx              # Test case suite
└── test_execution_and_bug_report/
    └── OrangeHRM_Test_Execution_Bug_Report.xlsx   # Execution results & bug report
```

---

## Documents

### Test Plan (`test_plan/OrangeHRM_TestPlan.doc`)
Outlines the overall testing strategy, including:
- Scope and objectives
- Features to be tested / not tested
- Testing approach and methodology
- Entry and exit criteria
- Test environment details
- Roles and responsibilities
- Schedule and deliverables

### Test Cases (`test_cases/OrangeHRM-TestCase.xlsx`)
A detailed suite of manual test cases covering key OrangeHRM modules, each with:
- Test Case ID
- Module / Feature name
- Test scenario and description
- Pre-conditions
- Step-by-step test steps
- Expected results
- Actual results
- Pass / Fail status
- Priority and severity

### Test Execution & Bug Report (`test_execution_and_bug_report/OrangeHRM_Test_Execution_Bug_Report.xlsx`)
Captures the outcomes of test execution runs and all defects discovered, including:
- Execution date and tester name
- Test case execution status (Pass / Fail / Blocked / Not Executed)
- Bug ID, title, and description
- Steps to reproduce
- Expected vs. actual behavior
- Severity and priority
- Bug status (Open / In Progress / Resolved / Closed)
- Screenshots / references (if any)

---

## Application Under Test

| Property       | Details                                          |
|----------------|--------------------------------------------------|
| Application    | OrangeHRM                                        |
| Type           | Open Source HR Management System                 |
| Demo URL       | https://opensource-demo.orangehrmlive.com/       |
| Default Credentials | Username: `Admin` / Password: `admin123`   |

---

## Modules Covered

- Login / Authentication
- Dashboard
- Admin Management
- PIM (Personal Information Management)
- Leave Management
- Time & Attendance
- Recruitment
- My Info
- Directory
- Maintenance

---

## Tools Used

| Tool              | Purpose                        |
|-------------------|--------------------------------|
| Microsoft Excel   | Test cases & bug reports       |
| Microsoft Word    | Test plan documentation        |
| OrangeHRM Demo    | Application under test         |

---

## How to Use This Project

1. **Start with the Test Plan** — Review `test_plan/OrangeHRM_TestPlan.doc` to understand the scope and approach.
2. **Review Test Cases** — Open `test_cases/OrangeHRM-TestCase.xlsx` to explore all defined test scenarios.
3. **Check Execution Results** — Open `test_execution_and_bug_report/OrangeHRM_Test_Execution_Bug_Report.xlsx` to review execution status and raised bugs.

---

## Author

Manual testing project created for QA practice and learning purposes using the OrangeHRM demo environment.
